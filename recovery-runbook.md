# Recovery Runbook

## When to use
Use this procedure if `working/practice-data.csv` is missing or damaged.

## Recovery steps

1. Confirm that `backups/practice-data.csv` exists.
2. Restore the working file from the backup:

   ```powershell
   Copy-Item .\backups\practice-data.csv .\working\practice-data.csv
   ```

3. Verify that the working file exists:

   ```powershell
   Test-Path .\working\practice-data.csv
   ```

4. Compare the file hashes:

   ```powershell
   Get-FileHash .\working\practice-data.csv
   Get-FileHash .\backups\practice-data.csv
   ```

5. Check the record count:

   ```powershell
   (Import-Csv .\working\practice-data.csv).Count
   ```

## Expected results
- The file exists (`True`).
- Both SHA256 hashes match.
- The working file contains 24 records.

## Evidence
Save a screenshot of the verification output in the `evidence` folder.

If any check fails, do not mark recovery as successful.