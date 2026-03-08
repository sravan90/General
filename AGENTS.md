## Cursor Cloud specific instructions

This is a single-file R project (`My_First_ML_Project`) that runs logistic regression on HMDA loan data via PostgreSQL/ODBC.

### Prerequisites (installed by VM snapshot, not by update script)

- **R 4.3+** with packages: `RODBC`, `bitops`, `ROCR`
- **PostgreSQL 16** with a database `hmdalab`, user `gpadmin`/`changeme`
- **unixODBC** with `odbc-postgresql` driver; system DSN `hmdalab` configured in `/etc/odbc.ini`

### Running the script

1. Start PostgreSQL if not already running: `sudo pg_ctlcluster 16 main start`
2. The script expects `~/FINAL_LAB` directory to exist (`mkdir -p ~/FINAL_LAB`).
3. The script has no `.R` extension. Run with: `Rscript /workspace/My_First_ML_Project`
4. Since there is no X11 display, wrap with `pdf()` / `dev.off()` to capture plots:
   ```
   Rscript -e 'pdf("output.pdf")' -e "$(cat /workspace/My_First_ML_Project)" -e 'dev.off()'
   ```

### Database

- The table `team1_final_table` must exist in the `hmdalab` database with columns: `action_type_pred`, `loan_type`, `loan_amount`, `preapproval`, `lien_status`, `applicant_income`, `applicant_sex`, `loan_purpose`.
- `pg_hba.conf` uses `md5` auth for local non-postgres connections (changed from default `peer`).

### Gotchas

- The ODBC DSN name `hmdalab` in `/etc/odbc.ini` must exactly match the `odbcConnect("hmdalab", ...)` call in the script.
- `plot()` calls will fail if no graphics device is open and no display is available. Always open a `pdf()` device first in headless environments.
- There is no test suite, linter, or build system in this repo. Validation is done by running the script and checking for successful output (confusion matrices, AUC values).
