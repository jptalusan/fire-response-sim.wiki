This page sets up [FIRE_response](https://github.com/jptalusan/fire-response-sim) on a RHEL 8.10 server from scratch, checks it, runs it day to day and removes it.
The README's quick start runs the same commands without the explanations.

## 1. Server

- RHEL 8.10 on x86_64. Rocky Linux 8.10 works the same way.
- 4 CPUs and 16 GB of RAM for the Tennessee OSRM build. Bigger regions need more.
- 30 GB of free disk. A full build on a fresh Rocky 8.10 machine used 15 GB, operating system included.
- Internet access during the build, for packages, ONNX Runtime from NuGet and the OSRM road network
- A user with `sudo`
- The data bundle `fire_response_data.zip` and its download link, from the maintainer

RHEL installs packages only once the server is registered with Red Hat.

```bash
sudo subscription-manager status
```

A registered server shows `Overall Status: Current`, or says it uses Simple Content Access.
Otherwise register it with `sudo subscription-manager register` and your Red Hat account.
Rocky Linux has no registration, so skip this step there.

## 2. Docker

RHEL 8 ships podman, and Docker CE replaces it.

```bash
sudo dnf install -y dnf-plugins-core git unzip openssl
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y --allowerasing docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

`--allowerasing` removes podman, buildah and runc, whose packages conflict with Docker's.
The install can print `could not load docker-af-alg-deny.cil SELinux policy` and a similar line for vsock. A test install on Rocky 8.10 printed both, finished, and ran the stack with SELinux enforcing.
Docker is now installed and not yet running.

## 3. Docker's address ranges

Docker gives its networks addresses in `172.17.0.0/16` to `172.31.0.0/16` and in `192.168.0.0/16`.
When one of its networks overlaps a network the server talks to, Docker's route wins as soon as it starts.
Connections from that network stop, SSH included, and the server can then only be reached from its console.

Check before starting Docker:

```bash
echo "$SSH_CLIENT"   # the first field is the address you connect from
ip -4 route          # the networks the server reaches
```

If any of those addresses is in `172.17.0.0` to `172.31.255.255` or in `192.168.0.0` to `192.168.255.255`, give Docker a range that neither the server nor your network uses.
`10.200.0.0/16` below is an example, so check it against your network first.

```bash
sudo mkdir -p /etc/docker
echo '{"default-address-pools": [{"base": "10.200.0.0/16", "size": 24}]}' | sudo tee /etc/docker/daemon.json
```

Each Docker network then gets a `/24` from that range.
When no address is in those ranges, skip this step.

## 4. Start Docker and open the firewall

```bash
sudo systemctl enable --now docker
sudo docker info --format '{{.ServerVersion}}'
```

The second command prints Docker's version once it runs.
`enable` also starts Docker on every boot.

When firewalld runs, open the UI and API ports, which are your `WEB_PORT` and `BACKEND_PORT`:

```bash
systemctl is-active firewalld     # prints "active" when it runs
sudo firewall-cmd --permanent --add-port=8081/tcp --add-port=8000/tcp
sudo firewall-cmd --reload
```

Minimal and cloud images often have no firewalld, and then this step is not needed.
OSRM listens on 127.0.0.1 only, so it needs no port.

To run `docker` without `sudo`, add your user to the `docker` group with `sudo usermod -aG docker $USER` and log in again.
Members of that group have root access to the server through Docker.
This page uses `sudo docker` throughout.

## 5. Code and data

```bash
git clone https://github.com/jptalusan/fire-response-sim.git
cd fire-response-sim
curl -fL -o fire_response_data.zip '<link from the maintainer>'
sha256sum fire_response_data.zip
unzip -q fire_response_data.zip
(cd data && sha256sum -c SHA256SUMS --quiet)
```

The data holds fire department records under a data-sharing agreement, so its link is not written in the repository.
For a Dropbox link, change `dl=0` at its end to `dl=1`, or curl saves the preview page instead of the file.
`sha256sum` should print the SHA-256 that `data/README.md` gives for the current bundle.
The last command checks every file against its checksum and prints nothing when all are intact.

`data/README.md` lists which files each feature needs.
Every file in `data/` must be readable by every user, because nginx in the `web` container serves the station files to the browser.
The bundle is packed that way.

## 6. Settings

```bash
cp .env.example .env
echo "SECRET_KEY=$(openssl rand -hex 32)" >> .env
```

`SECRET_KEY` signs login tokens.
Without it the backend signs them with a fixed development key that anyone can read in the code.
Changing it logs every user out.

The [Configuration](https://github.com/jptalusan/fire-response-sim#configuration) table in the README lists every setting.
These are the ones you are most likely to change in `.env`:

| Setting | Change it when |
|---|---|
| `WEB_PORT`, `BACKEND_PORT` | Another program uses 8081 or 8000. Open the new ports in the firewall. |
| `CORS_ALLOWED_ORIGINS` | Your own frontend calls the API from another origin. List its origins, separated by commas. |
| `COOKIE_SAMESITE`, `COOKIE_SECURE` | Your frontend is on another site (`none` and `true`), or the site uses HTTPS (`COOKIE_SECURE=true`). |
| `OSRM_PBF_URL` | You need another region. It must contain 36.16,-86.78 and every station. |
| `SIMULATOR_BUILD_TYPE` | You want a faster simulator. `Release` builds it with `-O2`, and the default `Debug` keeps debug symbols. |
| `LOG_LEVEL` | You need every request and job step in the service logs (`debug`). |

Before production:

- Keep `PORTAL_AUTH_ENABLED=false` unless a trusted portal sits in front of the API. When it is `true`, `POST /auth/portal-login` logs in any username without a password.
- Serve the UI over HTTPS through your own reverse proxy, and set `COOKIE_SECURE=true`.

## 7. Build and start

```bash
sudo docker compose build
sudo docker compose run --rm --no-deps backend python -m core.check_data
sudo docker compose up -d --wait
sudo docker compose ps
```

The first build takes about 15 minutes.
It compiles Boost and the simulator, downloads ONNX Runtime 1.22.1, builds the UI, and downloads and processes the OSRM road network.
Later builds reuse every step whose inputs did not change. OSRM rebuilds its routing files when Geofabrik has published a newer road network, which happens daily.

`core.check_data` lists every required data file that is missing and every required CSV with Windows line endings, and exits 1 when it finds one.
`up -d --wait` returns once the backend, web and OSRM services report healthy.
`ps` lists all four services as running.

## 8. Check the install

```bash
curl -fsS http://localhost:8000/health                                              # {"status":"ok"}
curl -fsS -o /dev/null -w '%{http_code}\n' http://localhost:8081/data/stations.csv  # 200
sudo scripts/smoke_test.sh
```

The smoke test builds and starts a second copy of the stack, named `fire_response_smoke`, on ports 18000, 18081 and 18085, with its own temporary database and logs.
It checks the data, the simulator's ONNX Runtime, an OSRM route, the API, one `fire` and one `ems_fire` simulation, the requests the API must reject, the simulator's exit code for a bad option, the web proxy and the worker log level.
It prints `All checks passed` and then removes the copy, which prints some more lines.
When the data check fails, it removes the copy and stops.
When a later check fails, it prints `FAIL` lines and leaves the copy running for inspection.
Remove that copy with `sudo docker compose -p fire_response_smoke down` before running the test again.

Then open `http://<server>:8081` in a browser and register a user.
The map shows the stations, and the simulation form runs a job and shows its result.

To run a job without the browser, follow [Using the API](https://github.com/jptalusan/fire-response-sim#using-the-api) in the README.

## 9. Operations

Run these from the `fire-response-sim` folder.

| Task | Command |
|---|---|
| See the services | `sudo docker compose ps` |
| Follow the API and worker logs | `sudo docker compose logs -f backend worker` |
| See one job's simulator output | `ls logs/job_<id>/`. `sim.log` is always at debug level, and `stdout.log` is the console output. |
| Restart | `sudo docker compose restart && sudo docker compose up -d --wait`. The second command waits until the services are healthy again. |
| Stop, then start again | `sudo docker compose down`, then `sudo docker compose up -d --wait` |
| Apply a change to `.env` | `sudo docker compose up -d --wait` |
| Change `SIMULATOR_BUILD_TYPE` | `sudo docker compose build backend && sudo docker compose up -d --wait` |
| Change the OSRM region | Set `OSRM_PBF_URL`, then `sudo docker compose build osrm && sudo docker compose up -d --wait` |
| Update after `git pull` | `sudo docker compose build && sudo docker compose up -d --wait` |
| Back up users and jobs | `sudo docker compose down && sudo cp -a storage ~/storage-backup-$(date +%F) && sudo docker compose up -d --wait`. `storage/` holds the database with every user, job and result. Copy `logs/` the same way to keep each job's simulator output. |
| Restore a backup | `sudo docker compose down && sudo rm -rf storage && sudo cp -a ~/storage-backup-<date> storage && sudo docker compose up -d --wait` |
| Clear cached incident queries | `sudo rm -rf data/incidents/*/*/query` |
| Free leftover build steps | `sudo docker builder prune -f`. It applies to every project on the server. |

The stack starts again after a reboot, because Docker starts on boot and every service has `restart: unless-stopped`.
A stack stopped with `down` stays down.

The containers run as root, so files they write in `storage/`, `logs/` and `data/incidents/**/query/` belong to root.

To log in without a password while debugging, set `PORTAL_AUTH_ENABLED=true`, run `sudo docker compose up -d --wait`, and send a username only:

```bash
curl -c ~/debug-cookies.txt -X POST http://localhost:8000/auth/portal-login \
  -H 'Content-Type: application/json' -d '{"username":"debug"}'
```

Anyone who can reach the API can then log in as anyone, so set it back to `false` and run `sudo docker compose up -d --wait` again afterwards.
Tokens issued while it was on keep working for up to 6 hours, and the users it created stay in the database.
To end those sessions at once, also set a new `SECRET_KEY` before running `up -d --wait`, which logs every user out.

## 10. Teardown

Remove the stack and everything it wrote:

```bash
cd ~/fire-response-sim                   # the folder you cloned into
sudo docker compose down --rmi all       # delete the containers, network and images
cd .. && sudo rm -rf fire-response-sim   # delete the code, data, users, jobs and job logs
sudo docker builder prune -af            # delete the build cache
sudo docker system df                    # what Docker still holds
```

`rm -rf` needs `sudo` because the containers wrote `storage/` and `logs/` as root.
`docker builder prune -af` deletes the build cache of every project on the server.

To also remove Docker from a test server, which deletes every image, container and volume on it:

```bash
sudo systemctl disable --now docker docker.socket containerd
sudo dnf remove -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo rm -rf /var/lib/docker /var/lib/containerd /etc/docker
sudo rm -f /etc/yum.repos.d/docker-ce.repo
```

If you opened firewall ports in step 4, close them:

```bash
sudo firewall-cmd --permanent --remove-port=8081/tcp --remove-port=8000/tcp
sudo firewall-cmd --reload
```

Docker's network route stays until the next reboot.
git, unzip, openssl and dnf-plugins-core from step 2 stay installed, and a backup copied to your home folder stays there owned by root.

## 11. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| SSH or other connections stop when Docker starts | Docker took an address range your network uses. This happens when you connect from an address in `172.17.0.0` to `172.31.255.255` or in `192.168.0.0` to `192.168.255.255`. From the server's console, run `sudo docker compose down` in the project folder, then `sudo mkdir -p /etc/docker` and `echo '{"default-address-pools": [{"base": "10.200.0.0/16", "size": 24}]}' \| sudo tee /etc/docker/daemon.json`, reboot, and run `sudo docker compose up -d --wait`. The reboot clears Docker's old routes, and `down` makes the stack create its network again from the new range. Writing the file before Docker first starts avoids the problem, as in step 3. |
| The UI answers `curl` on the server but not from other machines | firewalld blocks the port. Run `sudo firewall-cmd --permanent --add-port=8081/tcp` and `sudo firewall-cmd --reload`, using your `WEB_PORT`. A frontend of your own that calls the API from the user's browser also needs your `BACKEND_PORT` open, 8000 by default. Step 10 closes the ports again. |
| `port is already allocated` | Another program uses the port. Change `BACKEND_PORT`, `WEB_PORT` or `OSRM_HOST_PORT` in `.env`. |
| The OSRM build is killed | The build ran out of memory. Use a smaller region or a server with more RAM. |
| `core.check_data` exits 1, or a job fails with a missing file | The data folder is incomplete. Compare it with `data/README.md`. |
| The map shows no stations, and `/data/stations.csv` returns 403 | A file in `data/` is not readable by every user. Run `sudo chmod -R a+rX data`. |
| `Permission denied` on mounted folders | SELinux is blocking the mount. The `:z` suffix in `docker-compose.yml` relabels the folders. Check `sudo ausearch -m avc -ts recent`. |
| Files in `data/` change their SELinux label | `:z` relabels the host folders it mounts. Do not point `DATA_PATH` at a system folder. |
| `version 'VERS_1.22.1' not found` | The simulator found a different ONNX Runtime. The image sets `LD_LIBRARY_PATH=/opt/fire/lib`, so do not mount another ONNX Runtime over it. |
| A FIREBEATS job is rejected with "needs the default station roster" | `beats.bin` lists stations by their position in the default roster. Use `nearest` for a custom or optimized layout. |
| The smoke test fails with HTTP 404 for `/data/` files | An earlier failed smoke run is still up with an old data folder. Run `sudo docker compose -p fire_response_smoke down` and run the test again. |

A failed job shows its error in `GET /api/jobs/<id>` and in the UI.
When the simulator stops, the error gives its exit code, the end of its stderr and the end of `logs/job_<id>/sim.log`.

| Simulator exit code | Meaning |
|---|---|
| 2 | A setting or an input file is wrong. The `FATAL:` line names the setting, or the file and line. Fix the data or the request. |
| 3 | OSRM failed, or the simulation failed after it started. The `FATAL:` line has the cause, such as the OSRM URL and its answer. |

`API_REFERENCE.md` in the repository lists every error a job can end with.
