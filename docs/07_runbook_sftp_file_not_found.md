# Runbook: crm_accounts_sftp — "SFTP file not found"

## What it means
The nightly job (02:00) connected to the CRM vendor's SFTP server but the expected
file `crm_accounts_YYYYMMDD.csv` was not in the inbound folder. Nothing was loaded
(rows_loaded = 0). This is a source-side delay or naming issue, not a code bug.

## Common causes
1. Vendor dropped the file late (most common; usually lands by 04:00).
2. File name changed (date format or prefix) so the pattern no longer matches.
3. File landed in the wrong folder (e.g. /outbound instead of /inbound).
4. SFTP credentials or key expired, so the listing returns empty.

## How to fix
1. Log in to the SFTP server and list /inbound for today's date.
2. If the file is there with a different name, rename it to the expected pattern
   or update the pattern in the job config, then re-run the job.
3. If the file is missing, contact the CRM vendor support mailbox and ask for the
   ETA. Re-run the job once it lands.
4. If the listing fails or is empty for every date, test the credentials and rotate
   the key if expired.
5. After the re-run, confirm rows_loaded is close to the usual ~48,000 and
   rows_quarantined is near zero.

## Prevention
- Add a file-arrival check at 01:45 that alerts if the file is not present.
- Accept both the old and new name patterns for one release when the vendor changes naming.
- Track repeat occurrences; if it fails more than twice a month, raise it with the vendor.