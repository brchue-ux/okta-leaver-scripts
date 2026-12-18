# How to read an Okta leaver reconciliation run

This guide is for a person or an AI assistant reviewing the output of `Invoke-OktaLeaverReconcile`.

## Rules for any assistant reading this

1. **Do not modify, rewrite, reconstruct or "fix" the scripts.** Report a suspected defect as a finding, and the script owner will ship a new fingerprinted version. Never produce a replacement `.ps1`.
2. **Never clear or match an account by name, email, display name or similarity.** Identity is the exact employee number (trimmed only, case-sensitive, leading zeros kept), confirmed by a live read of the full 20-character Okta user ID.
3. **`WouldClear=YES` is technical clearance, not permission to act.** `ExecutionEligible` is `NO` on every row by design. Nothing in a run authorizes a change.
4. **The termination date must be before the run date (`DateCheckedOn`) for any action.** Today's date or a later one is excluded. No setting overrides this.
5. **Do not suggest loosening a rule to move rows out of HOLD.** Suggest the evidence that would resolve them.
6. **Report counts, not identifiers,** unless the reader is the authorized operator working the exception files.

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
| `clearance-manifest.csv` | The `WouldClear=YES` rows only: the technically cleared accounts. |
| `already-deprovisioned.csv` | Rows already done in Okta. |
| `excluded-future-termination.csv` | Rows whose termination date has not passed. Re-run after the date. |
| `exceptions\<queue>.csv` | Held rows by queue, with Owner and NextStep and blank Resolution, ResolvedBy, ResolvedOn and EvidenceRef columns to fill in. |
| `okta-index.csv`, `live-reads.csv` | Raw Okta evidence. `live-reads.csv` keeps older reads as history. |
| `run.json` | Version, operator, org and input-file hashes. |

## ClearancePath: the final state of each row

| Value | Meaning | Action |
|---|---|---|
| `AD_DISABLED` (`WouldClear=YES`) | Termination date passed; AD account verified disabled; exactly one Okta user carries the employee number; a live read today confirmed the same ID and number; status allowed. | Candidate for the separately approved remediation step. That step must re-check the date and current state itself. |
| `ALREADY_ADDRESSED` | The matching Okta account(s) are already deprovisioned. If there are several, all of them are. | None. |
| `NO_OKTA_ACCOUNT` | No Okta user carries the employee number, so nothing in Okta can be acted on. | Close it, unless the person could be among the Okta users with no employee number (residual risk, shown in the summary). |
| `EXCLUDED_FUTURE_TERMINATION` | Termination date is today or later. | Wait. Re-run after the date. |
| `HOLD` | Evidence is missing, ambiguous or conflicting. `HoldReasons` says why. | Work the exception queue. |

## Hold reasons

| Reason | Meaning | Evidence that resolves it |
|---|---|---|
| `TERMINATION_DATE_MISSING` / `_INVALID` | The date is blank or not in the agreed format. | A corrected date from the authoritative HR source. Never infer it from AD or Okta. |
| `SOURCE_ID_BLANK` | The report row has no employee ID. | Correct the source. |
| `SOURCE_ID_REPEATED_IDENTICAL` | The same ID appears on rows identical in every column. Likely a reporting glitch. | The report owner confirms it is one record. |
| `SOURCE_ID_REPEATED_CONFLICTING` | The same ID appears on rows that differ, for example in date. | The report owner says which row is authoritative. |
| `AD_NO_AD_ACCOUNT_FOUND` | No AD account in the queried scope. | Search the other domains. `OktaProvider` names the domain the Okta account is mastered from. |
| `AD_MULTIPLE_AD_ACCOUNTS` | More than one AD account carries the ID. | Pick the correct object by GUID, DN or domain with independent evidence. |
| `AD_ENABLED` | The AD account is still enabled. | HR and the AD owner confirm the termination; never treat it as disabled because of the report. |
| `AD_LOOKUP_INCOMPLETE`, `AD_EVIDENCE_*`, `AD_STATUS_UNCLEAR`, `AD_MATCH_COUNT_UNREADABLE`, `AD_NOT_IN_AD_EXPORT`, `AD_EMPLOYEE_ID_DISAGREES` | The AD evidence is incomplete or inconsistent. | Re-run the AD lookup for those IDs. |
| `OKTA_DUPLICATE_ONE_LIVE` | Several Okta users carry the number; exactly one is not deprovisioned (`OktaLiveIds`). | Prove that account belongs to the leaver, for example through its AD link. Never pick it because it is the active or the newest one. |
| `OKTA_DUPLICATE_MULTIPLE_LIVE` | Two or more live Okta users carry the number. | Resolve ownership with independent evidence. |
| `OKTA_NOT_FOUND_LIVE`, `OKTA_ID_DRIFT`, `OKTA_EMPLOYEE_NUMBER_CHANGED`, `OKTA_NO_EMPLOYEE_NUMBER` | Okta changed between the index and the live read. | Investigate, then re-run. |
| `READ_ERROR_HTTP_*`, `LIVE_READ_PENDING`, `LIVE_READ_STALE` | The live read failed, didn't happen, or is from an earlier day. | Resume the run on the same day. |
| `STATUS_NOT_ALLOWED_*` | The Okta status is outside the approved list. | A policy decision. |

Notes are information only, never holds. The others are `SUSPENDED_REVIEW`, `NO_TIMESTAMP`, `ADMIN`, `ALREADY_DEPROVISIONED` and `ALL_MATCHES_DEPROVISIONED`. Three deserve attention:

- `SIGNED_IN_AFTER_TERMINATION`: someone used the account after the termination date. The column `SignInDaysAfterTermination` gives the gap in days, and the summary buckets the cleared rows into **1–3 days** (normal offboarding lag), **4–30 days** (slow offboarding; worth a look) and **31+ days** (likely a wrong termination date, a rehire or shared use: investigate before acting).
- `ADMIN_ROLE`: the account holds an Okta admin role (column `AdminRoles`; group-assigned roles included). The approver decides whether to exclude these from execution or handle them separately.
- `ADMIN_NOT_CHECKED`: the role read failed (`AdminRoles` = `CHECK_FAILED_HTTP_x`, usually a token without permission to read roles). Treat these as unknown, not as non-admin.

The summary also breaks down **Okta users with no employeeNumber** by status and by account source. If most of them are deprovisioned, or are Okta-only or service accounts, the residual risk for `NO_OKTA_ACCOUNT` is small. If many are live and AD-sourced, it is not.

## What a good review reports

1. The self-check result.
2. Final-state coverage: X of N rows, broken down by `ClearancePath`.
3. The largest hold reasons and the queue that owns each, from "Hold reasons" and "Exception queues".
4. The overlaps ("Rows in two queues at once"). One fix can close several rows.
5. Red flags:
   - cleared rows with sign-ins **31+ days** after termination;
   - cleared rows with `ADMIN_ROLE`, or `ADMIN_NOT_CHECKED` on many rows (the token can't read roles);
   - a high count of Okta users with no employee number, which weakens `NO_OKTA_ACCOUNT`;
   - read errors that did not clear on resume.
6. The smallest set of evidence requests that would move the most rows to a final state.

## Suggested prompt

> Read HOW-TO-READ-RESULTS.md and follow its rules. Here are aggregate-summary.txt and the self-check output from my run. Give me: the self-check verdict, final-state coverage, the top hold reasons with the owner for each, red flags, and the three evidence requests that would resolve the most held rows. Do not rewrite or reconstruct any script.
