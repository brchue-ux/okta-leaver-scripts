# leaver-config.psd1: Config template (read-only copy for review)

This is a text copy for reading and review only. **Do not run it, and do not rebuild a script from it.**
Run only the real `leaver-config.psd1`, installed with the update command. Its fingerprint must be:

`5D4F4E3B711E5615011C5E5403EF1BE28AED90EDB81717DD4F9C6EC29CC84DCC`

````powershell
# Okta leaver reconciliation - your work values. Fill in once; keep this file on the work machine.
# No token goes here: the script asks for it (hidden) each run.
@{
    # Okta org: bare base URL and the org ID it must resolve to (both required)
    OktaUrl               = 'https://CHANGE_ME.okta.com'
    ExpectedOrgId         = 'CHANGE_ME'

    # Input files (full paths)
    TerminationCsv        = 'C:\CHANGE_ME\termination-report.csv'
    AdEvidenceCsv         = 'C:\CHANGE_ME\ad-evidence.csv'
    AdminEvidenceCsv      = ''              # optional list of admin Okta user IDs; '' = not supplied

    # Column names exactly as they appear in the header rows
    EmployeeIdColumn      = 'EmployeeId'      # termination report
    TerminationDateColumn = 'TerminationDate' # termination report: the EFFECTIVE termination date
    AdEmployeeIdColumn    = 'EmployeeId'      # AD evidence file

    # Exact date format(s) the report uses, checked in Notepad (not Excel). Several: separate with ';'
    TerminationDateFormat = 'yyyy-MM-dd'

    # Windows time zone ID of the business calendar
    BusinessTimeZone      = 'Eastern Standard Time'

    # Okta statuses that may clear (default: everything except DEPROVISIONED)
    AllowedStatuses       = 'ACTIVE,PASSWORD_EXPIRED,PROVISIONED,STAGED,RECOVERY,LOCKED_OUT,SUSPENDED'

    # Read app and group access for cleared accounts (recommended: needed for a rollback record)
    CaptureAccess         = $true

    # Run folder parent; '' = %USERPROFILE%\OktaLeaverReconcile
    OutputRoot            = ''

    # Tuning
    EstimatedUsers        = 125000
    MaxRequestsPerMinute  = 300
}
````
