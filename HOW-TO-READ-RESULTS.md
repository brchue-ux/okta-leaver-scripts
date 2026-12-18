# How to read an Okta leaver reconciliation run

This guide is for a person or an AI assistant reviewing the output of `Invoke-OktaLeaverReconcile` v1.6 or later.

## Rules for any assistant reading this

1. **Do not modify, rewrite, reconstruct or "fix" the scripts.** Report a suspected defect as a finding, and the script owner will ship a new fingerprinted version. Never produce a replacement `.ps1`.
2. **Never clear or match an account by name, email, display name or similarity.** Identity is the exact employee number (trimmed only, case-sensitive, leading zeros kept), confirmed by a live read of the full 20-character Okta user ID.
3. **`WouldClear=YES` is technical clearance, not permission to act.** `ExecutionEligible` is `NO` on every row by design. Nothing in a run authorizes a change.
4. **The termination date must be before the run date (`DateCheckedOn`) for any action.** Today's date or a later one is excluded. No setting overrides this.
5. **Do not suggest loosening a rule to move rows out of HOLD.** Suggest the evidence that would resolve them.
6. **Report counts, not identifiers,** unless the reader is the authorized operator working the exception files.
7. **The HR termination is the authority (agreed policy from v1.6).** AD is supporting evidence: AD disabled, every AD account disabled, or no AD account at all lets a row clear; AD still enabled holds it for the AD team. Employee IDs are never reassigned to a different person, so every live Okta account carrying the number belongs to the leaver.

## First step: the self-check

Before reading anything else, run `Test-LeaverRun.ps1` on the run folder. It reads local files only and prints counts only.

- **ALL CHECKS PASSED:** the output is internally consistent. Every cleared row meets every clearance rule, nothing is authorized for execution, and future-dated and bad-date rows never cleared.
- **Any FAIL:** do not use the manifest. Report the names of the failing checks to the script owner.

## Files in a run folder

| File | What it is |
|---|---|
| `aggregate-summary.txt` | Counts only, with no identifiers. Start here. |
| `summary.json` | The same counts plus input-file hashes, rules used and timings. |
| `all-rows.csv` | One row per termination-report row, in source order, keyed `R000001`… |
| `clearance-manifest.csv` | **One row per Okta account** to clear. A leaver with two live accounts has two rows; `SourceRowKeys` lists the report rows behind each account. |
| `multi-ad-employees.csv`, `multi-ad-accounts.csv` | Written by `Get-MultiAdAccounts.ps1`: every AD account for employees with several, and whether they look like one person (`Pattern`). Used as AD evidence by the next reconciliation when at most 7 days old. |
| `ad-team-followup.csv` | For the AD team: leavers whose AD account is still enabled (held), and cleared leavers with no AD account at all. |
| `already-deprovisioned.csv` | Rows already done in Okta. |
| `excluded-future-termination.csv` | Rows whose termination date has not passed. Re-run after the date. |
| `exceptions\<queue>.csv` | Held rows by queue, with Owner and NextStep and blank Resolution, ResolvedBy, ResolvedOn and EvidenceRef columns to fill in. |
| `okta-index.csv`, `live-reads.csv` | Raw Okta evidence. `live-reads.csv` keeps older reads as history. |
| `run.json` | Version, operator, org and input-file hashes. |

## ClearancePath: the final state of each row

| Value | Meaning | Action |
|---|---|---|
| `HR_TERMINATED` (`WouldClear=YES`) | Termination date passed on every report row for the employee; AD disabled, all AD accounts disabled, or no AD account; every Okta account with the number read live today with the same ID and number; no account signed in during the last 30 days (when the termination is older); status allowed. Notes say which AD basis applied (`AD_DISABLED`, `ALL_AD_ACCOUNTS_DISABLED`, `NO_AD_ACCOUNT`) and whether duplicates were involved. | Candidate for the separately approved remediation step. That step must re-check the date and current state itself. |
| `ALREADY_ADDRESSED` | The matching Okta account(s) are already deprovisioned. If there are several, all of them are. | None. |
| `NO_OKTA_ACCOUNT` | No Okta user carries the employee number, so nothing in Okta can be acted on. | Close it, unless the person could be among the Okta users with no employee number (residual risk, shown in the summary). |
| `EXCLUDED_FUTURE_TERMINATION` | Termination date is today or later. | Wait. Re-run after the date. |
| `HOLD` | Evidence is missing, ambiguous or conflicting. `HoldReasons` says why. | Work the exception queue. |

## Hold reasons

| Reason | Meaning | Evidence that resolves it |
|---|---|---|
| `TERMINATION_DATE_MISSING` / `_INVALID` | The date is blank or not in the agreed format. | A corrected date from the authoritative HR source. Never infer it from AD or Okta. |
| `SOURCE_ID_BLANK` | The report row has no employee ID. | Correct the source. |
| `SOURCE_DATES_DISAGREE` | The employee appears on several report rows and not all of them have a passed date. | The report owner corrects the dates. (When every row has a passed date the employee clears, with the note `SOURCE_ID_REPEATED_*`.) |
| `AD_MULTIPLE_AD_ACCOUNTS` | More than one AD account carries the ID, and neither the AD file nor a multi-AD lookup gives each account's state. | Run `Get-MultiAdAccounts.ps1` (read-only AD lookup), then the reconciliation again; it picks the lookup up automatically. |
| `AD_MULTIPLE_DIFFERENT_NAMES` | The multi-AD lookup found accounts with unrelated names on one employee ID. They may be different people. | A person checks `multi-ad-employees.csv` and the AD owners correct the IDs. |
| `AD_MULTI_LOOKUP_INCOMPLETE` / `AD_MULTI_LOOKUP_NOT_FOUND` | The multi-AD lookup failed for this ID, or found no account now. | Run `Get-MultiAdAccounts.ps1` again against every domain. |
| `EMPLOYEE_ID_PLACEHOLDER_SUSPECTED` | The ID is on more than 5 AD accounts or Okta users (for example a value like 44444). It is a placeholder, not a person. | HR supplies the real employee ID. Never act on a placeholder. |
| `AD_ENABLED` | An AD account for the leaver is still enabled. This is what a rehire looks like, so the Okta account is not touched. | The AD team (see `ad-team-followup.csv`) either disables it, and the next run clears the row, or confirms a rehire. |
| `POSSIBLE_REHIRE_RECENT_SIGN_IN` | A live Okta account was signed into during the last 30 days although the termination is older than 30 days: someone is using it. | HR confirms whether the person was rehired or converted. |
| `AD_LOOKUP_INCOMPLETE`, `AD_EVIDENCE_*`, `AD_STATUS_UNCLEAR`, `AD_MATCH_COUNT_UNREADABLE`, `AD_NOT_IN_AD_EXPORT`, `AD_EMPLOYEE_ID_DISAGREES` | The AD evidence is incomplete or inconsistent. | Re-run the AD lookup for those IDs. |
| `OKTA_NOT_FOUND_LIVE`, `OKTA_ID_DRIFT`, `OKTA_EMPLOYEE_NUMBER_CHANGED`, `OKTA_NO_EMPLOYEE_NUMBER` | Okta changed between the index and the live read. | Investigate, then re-run. |
| `READ_ERROR_HTTP_*`, `LIVE_READ_PENDING`, `LIVE_READ_STALE` | The live read failed, didn't happen, or is from an earlier day. | Resume the run on the same day. |
| `STATUS_NOT_ALLOWED_*` | The Okta status is outside the approved list. | A policy decision. |

Notes are information only, never holds. The others are `AD_DISABLED`, `ALL_AD_ACCOUNTS_DISABLED`, `DUPLICATE_ONE_LIVE`, `DUPLICATE_MULTIPLE_LIVE`, `SOURCE_ID_REPEATED_*`, `SUSPENDED_REVIEW`, `NO_TIMESTAMP`, `ADMIN`, `ALREADY_DEPROVISIONED` and `ALL_MATCHES_DEPROVISIONED`. These deserve attention:

- `CREATED_AFTER_TERMINATION` / `ACTIVATED_AFTER_TERMINATION`: the Okta account was created or activated after the person left. Usually a bulk import or migration that loaded people who had already left; not rehire evidence by itself, so information only.
- `AD_MULTI_LOOKUP`: the AD basis came from the multi-AD lookup (one person, every account disabled).
- `NO_AD_ACCOUNT`: HR says terminated and no AD account exists. It clears (every Okta account is meant to have an AD account via the scheduled import), and the row is listed in `ad-team-followup.csv`.

- `SIGNED_IN_AFTER_TERMINATION`: someone used the account after the termination date. The column `SignInDaysAfterTermination` gives the gap in days, and the summary buckets the cleared rows into **1–3 days** (normal offboarding lag), **4–30 days** (slow offboarding; worth a look) and **31+ days** (likely a wrong termination date, a rehire or shared use: investigate before acting).
- `ADMIN_ROLE`: the account holds an Okta admin role. Admin roles never block clearance; a terminated admin is the most urgent account to deactivate. Glance at these in case one is a shared or emergency account.
- `ADMIN_NOT_CHECKED`: roles were not read (skipped, or the token cannot read roles). Information only.

The summary also breaks down **Okta users with no employeeNumber** by status and by account source. If most of them are deprovisioned, or are Okta-only or service accounts, the residual risk for `NO_OKTA_ACCOUNT` is small. If many are live and AD-sourced, it is not.

## What a good review reports

1. The self-check result.
2. Final-state coverage: X of N rows, broken down by `ClearancePath`, and the number of Okta accounts in the manifest.
3. The largest hold reasons and the queue that owns each, from "Hold reasons" and "Exception queues".
4. The overlaps ("Rows in two queues at once"). One fix can close several rows.
5. Red flags:
   - cleared rows with sign-ins **31+ days** after termination;
   - `POSSIBLE_REHIRE_*` holds, and AD still enabled for HR leavers;
   - cleared accounts with `ADMIN_ROLE` (prioritise; check for shared accounts);
   - a high count of Okta users with no employee number, which weakens `NO_OKTA_ACCOUNT`;
   - read errors that did not clear on resume.
6. The smallest set of evidence requests that would move the most rows to a final state.

## Suggested prompt

> Read HOW-TO-READ-RESULTS.md and follow its rules. Here are aggregate-summary.txt and the self-check output from my run. Give me: the self-check verdict, final-state coverage, the top hold reasons with the owner for each, red flags, and the three evidence requests that would resolve the most held rows. Do not rewrite or reconstruct any script.
