These fixes in [FIRE_response](https://github.com/jptalusan/fire-response-sim) change simulation results compared with the original code.

- The day-of-week model feature counts from Monday, as in training.
- Zone, category and incident-type features reach the model in the right columns.
- The interpolated travel-time cache tells apart points with the same longitude.
- INTERPOLATED stops with an error when an incident is in no zone, instead of using metres as seconds. A point on a beat's edge now belongs to that beat, as it does when incidents load.
- The incident added to end the run comes after the latest incident and stays out of the reports.
- Incidents with the same report time keep their file order on every platform.
- INTERPOLATED travel times follow `RANDOM_SEED`.
- INTERPOLATED keeps every part of a beat that has several parts.
- EMS hospital choice reads the incident's own beat.
- EMS hospital choice skips "Not Applicable" destinations. Their share goes to the nearest hospital, like the share of rare hospitals the file leaves out.
- Result tables take each incident's first station row whole, and report incidents with no incident row.
- The end date of a range is included.
- Synthetic incidents follow the seed.
- The UI sends Suppression Chief and EMS Chief separately, as the simulator and data do.
