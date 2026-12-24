# Task 4 – CSV Data Validation, Backup and Recovery

## Internship at Swyntex

This project demonstrates how to validate CSV data, manage backups, restore working files, and document recovery procedures using PowerShell.

## Project Objectives

- Organize original, backup, working, and test files.
- Validate CSV inputs and identify invalid data.
- Restore a working file from a backup.
- Verify file integrity using SHA-256 hashes.
- Confirm the restored file's record count.
- Maintain validation evidence and a recovery runbook.

## Project Structure

```text
task_4/
├── original/
├── backups/
│   └── practice-data.csv
├── working/
│   └── practice-data.csv
├── tests/
│   └── invalid-inputs.csv
├── evidence/
│   ├── validation-checks.txt
│   ├── validation-results.csv
│   └── recovery-notes.txt
├── recovery-runbook.md
└── README.md
```

## Validation Results

| Test ID | Test Case | Observed Result | Status |
|---------|-----------|-----------------|--------|
| T01 | Normal input | ACCEPTED | PASS |
| T02 | Missing or empty input | REJECTED: Empty input | PASS |
| T03 | Constraint violation | REJECTED: Invalid requests | PASS |

## Backup and Recovery

The working CSV file was restored from the backup folder and verified using the following PowerShell commands:

```powershell
Copy-Item .\backups\practice-data.csv .\working\practice-data.csv

Test-Path .\working\practice-data.csv

Get-FileHash .\working\practice-data.csv
Get-FileHash .\backups\practice-data.csv

(Import-Csv .\working\practice-data.csv).Count
```

### Expected Verification Results

- Working file exists: `True`
- Working and backup SHA-256 hashes match.
- Restored record count: `24`

## Evidence and Documentation

- `validation-checks.txt` — Observed validation output.
- `validation-results.csv` — Test cases and pass/fail results.
- `recovery-notes.txt` — Recovery observations.
- `recovery-runbook.md` — Step-by-step recovery instructions.

## Tools Used

- Windows PowerShell
- Visual Studio Code
- Git and GitHub
- CSV files

## Key Learnings

- CSV data validation
- PowerShell file management
- Backup and recovery procedures
- File integrity verification using SHA-256
- Test evidence and technical documentation

## GitHub Repository

https://github.com/DevAkshayPatil/swynex-task-4

---

Completed as part of the Swyntex internship program.
