# Deactivation engine: how it works and how to run it safely

`Invoke-OktaLeaverDeactivate-v1.0.ps1` is the only script in this repo that **changes Okta accounts**. It does that only when you ask for changes **and** type the exact confirmation it shows after the plan (for example `SUSPEND 25`). Without that, it builds a read-only plan.

Run it through the launcher, in PowerShell ISE:

```
Set-ExecutionPolicy -Scope Process Bypass -Force; & C:\Temp\7.2\Run-LeaverDeactivate.ps1
```

## The three actions

| Action | What happens | Can it be undone? |
|---|---|---|
| Suspend | Sign-in is blocked and open sessions are ended. App assignments are kept. Okta can only suspend ACTIVE accounts. | Yes, completely: choose Un-suspend. |
| Deactivate | The account becomes DEPROVISIONED. Direct app assignments are removed, and apps that provision automatically may disable or delete the person's account in that app. Group memberships are kept. | Only partly. Reactivating gives PROVISIONED (the person sets up again) and group-based apps come back. Direct assignments and anything deleted downstream do not come back. `restore-plan.csv` lists what was removed. |
| Un-suspend | Reverses this tool's own suspensions, and nothing else. | Suspend again. |

An ACTIVE account must have been suspended by this tool at least `SoakDays` days earlier (default 3) before it can be deactivated. Accounts that Okta cannot suspend (PASSWORD_EXPIRED, LOCKED_OUT, PROVISIONED, STAGED, RECOVERY) are deactivated directly.

## What is checked, twice, for every account

Every account is checked once for the plan, and again seconds before it is changed. A cleared row in the reconciliation is only the candidate list, never permission. An account is changed only if **all** of these hold:

1. It is in a finished v1.7 reconciliation run that is at most 7 days old, with `WouldClear=YES`.
2. A live Okta read by the full 20-character ID returns the same ID and the same employee number.
3. **Every** row for that employee in the **current** HR termination report has a valid date strictly before today. An employee missing from the report is held, because the termination may have been rescinded. Always point the config at the newest HR file.
4. A live AD lookup on every configured domain succeeds and finds no enabled account. An employee with no AD account is allowed, with the note `NO_AD_ACCOUNT`. The number of AD accounts must not have changed since the reconciliation.
5. A live Okta search for the employee number finds no live account missing from the reconciliation (a new account suggests a rehire), and no more than 5 accounts (a placeholder ID).
6. No sign-in in the last 30 days when the termination is older than 30 days.
7. It is not the token's own account, not on the exclusion list, does not own an active Okta API token (integrations would break), and has no service or shared-account marker in its login, names or user type.
8. Okta shows no status change in progress, and nobody re-enabled the account after this tool or the reconciliation acted. The tool never fights a deliberate reversal.

Admin roles never block. They are recorded as a note.

## Hold and skip reasons

| Reason | Meaning | What to do |
|---|---|---|
| `NOT_IN_CURRENT_TERMINATION_REPORT` | The newest HR file no longer lists the employee. | Confirm with HR before acting. |
| `TERMINATION_NOT_YET_PASSED`, `TERMINATION_DATE_MISSING_OR_INVALID` | The date rule failed. | Wait, or have HR fix the row. |
| `AD_ACCOUNT_ENABLED_OR_UNREADABLE` | An AD account with this employee ID is enabled. | AD team follow-up. |
| `AD_LOOKUP_FAILED`, `AD_ACCOUNTS_CHANGED_SINCE_RECONCILIATION` | The AD evidence is incomplete or has changed. | Re-run the reconciliation. |
| `NEW_OR_UNLISTED_OKTA_ACCOUNT_FOR_EMPLOYEE_ID` | Another live Okta account carries this ID. Possible rehire. | Investigate before acting. |
| `EMPLOYEE_ID_PLACEHOLDER_SUSPECTED` | The ID is on more than 5 AD or Okta accounts. | HR supplies the real ID. |
| `POSSIBLE_REHIRE_RECENT_SIGN_IN` | Someone signed in recently, long after the termination. | Investigate. |
| `OKTA_EMPLOYEE_NUMBER_CHANGED`, `OKTA_SEARCH_DOES_NOT_SHOW_ACCOUNT` | The identity link changed. | Investigate. |
| `OWNS_ACTIVE_API_TOKEN` | The account owns an Okta API token. | Move the integration to another token first. |
| `POSSIBLE_SERVICE_OR_SHARED_ACCOUNT` | The name looks like a service or shared account. | Confirm the owner. |
| `TOKEN_OWNER_ACCOUNT`, `EXCLUDED_BY_LIST` | Never touched by design. | None. |
| `NOT_SUSPENDED_FIRST`, `SOAK_NOT_FINISHED` | The deactivation soak period. | Suspend first, wait, then deactivate. |
| `UNSUSPENDED_BY_SOMEONE_ELSE`, `REACTIVATED_BY_SOMEONE_ELSE`, `REACTIVATED_SINCE_RECONCILIATION` | Someone re-enabled the account on purpose. | Ask why before acting. |
| `OKTA_STATUS_IN_TRANSITION` | Okta is mid-change on this account. | Re-run later. |
| `ALREADY_SUSPENDED`, `ALREADY_DEPROVISIONED`, `CANNOT_SUSPEND_STATUS_*` (skips) | Nothing to do for this action. | None. |

## Outcomes in results.csv

`VERIFIED` means the change was confirmed by reading the account again. `VERIFIED_AFTER_AMBIGUOUS` means Okta timed out or errored but the change had happened, confirmed by a read. `ALREADY_DONE` means someone else made the change first. `HELD_AT_FINAL_CHECK` means something changed between the plan and the change. `FAILED` means Okta refused, for example on status. `NOT_VERIFIED` and `UNCERTAIN` mean the read-back did not confirm the change: check the account. `NOT_ATTEMPTED` means the run stopped first.

## Safety behaviour

- The ledger (`deactivation-ledger.csv`) records an INTENT before every change and an outcome after it. If a run is interrupted (Ctrl+C, power cut), the next run first reads each unfinished account and records whether the change happened. Nothing is sent twice.
- Timeouts and server errors are never blindly repeated: the account is read first. A 429 waits for Okta's reset. A 401 or 403 on a change stops the run. Three failed or unconfirmed changes in a row stop the run.
- Create a file named `STOP` in the output folder to stop cleanly before the next account.
- The script can call only these Okta writes: suspend, unsuspend, deactivate (always without email), and end sessions. It cannot delete an account.
- The PC clock must match Okta's within 5 minutes. AD must answer a test lookup before anything starts.
- `aggregate-summary.txt` holds counts only and is safe to share. The other files hold identifiers and stay on the work PC.

## Suggested rollout

1. Plan only. Read `plan.csv` and the hold reasons.
2. Pilot: Suspend about 10 to 25 accounts (a pilot list, or the first ones in order). Wait a few days for complaints. Un-suspend any mistakes.
3. Deactivate the pilot accounts after the soak period.
4. Continue in batches. Re-run the reconciliation at least weekly, because the engine refuses runs older than 7 days.
