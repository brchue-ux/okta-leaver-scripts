# Invoke-OktaLeaverReconcile-v1.7.ps1: Main reconciliation script (read-only copy for review)

This is a text copy for reading and review only. **Do not run it, and do not rebuild a script from it.**
Run only the real `Invoke-OktaLeaverReconcile-v1.7.ps1`, installed with the update command. Its fingerprint must be:

`2182D1CFFD6A72BEA0689B8B2C9B7D7FB8ED8C4F09E9E4F0BE8CF3608BCF5C75`

````powershell
# Invoke-OktaLeaverReconcile v1.7 | Windows PowerShell 5.1 | READ-ONLY: GET requests only | ExecutionEligible is always NO
#
# Full-population reconciliation of the termination report against AD evidence and Okta.
# Nothing is written to Okta. The output is a report and a technical clearance manifest, not a command queue.
#
# INPUTS
#  -TerminationCsv   termination report; one row per source record. Column -EmployeeIdColumn (default EmployeeId).
#                    Required column -TerminationDateColumn (default TerminationDate), parsed ONLY with the exact
#                    format(s) in -TerminationDateFormat (e.g. 'yyyy-MM-dd' or 'M/d/yyyy'; separate several with ';').
#                    Repeated employee IDs are kept as separate rows. They clear only when EVERY row for the ID has a
#                    passed termination date (note SOURCE_ID_REPEATED_*); otherwise every row of that ID is held.
#  -AdEvidenceCsv    full AD scan, one row per employee ID. Required columns: <-AdEmployeeIdColumn>, ADMatchCount,
#                    ADStatus, UpstreamDisabled, ServersFailed, EvidenceStatus, VerifiedUtc, VerifiedBy.
#                    Optional: ADEmployeeId (the employeeID value AD returned; must equal the key),
#                    ADObjectId or ObjectGUID, ADDomain or Domain (passed through to the output).
#                    Duplicate or blank keys stop the run.
#  -AdminEvidenceCsv optional list of admin user IDs (full 20-character). Used for notes only; admin exclusion is an
#                    execution-scope decision made at the pilot manifest stage, not here.
#
#  -AdMultiAccountCsv optional multi-ad-employees.csv written by Get-MultiAdAccounts.ps1 (a live AD lookup of every
#                    account carrying each multi-AD employee ID). Used only for rows whose AD export state is
#                    MULTIPLE_AD_ACCOUNTS, only when the lookup is complete, at most 7 days old and not older than the
#                    AD export row. One person (patterns SAME_NAME_IN_SEVERAL_DOMAINS, SAME_PERSON_ADMIN_OR_SECONDARY,
#                    EMPLOYEE_NUMBER_ACCOUNT_PLUS_ONE, SAME_PERSON_SIMILAR_NAMES, ONLY_ONE_ACCOUNT_NOW) with every
#                    account disabled = MULTIPLE_AD_ALL_DISABLED (note AD_MULTI_LOOKUP); any enabled =
#                    MULTIPLE_AD_ONE_ENABLED; DIFFERENT_NAMES = MULTIPLE_AD_DIFFERENT_NAMES (held).
#  PLACEHOLDER GUARD: an employee ID on more than 5 AD accounts or more than 5 Okta users is a placeholder
#                    (e.g. 44444), never a person: held EMPLOYEE_ID_PLACEHOLDER_SUSPECTED, no live reads.
#
#  -BusinessTimeZone Windows time zone ID of the business calendar the termination dates are written in
#                    (e.g. 'Eastern Standard Time'). Required; there is no default and no workstation/UTC fallback.
#
# TERMINATION DATE RULE (applied to every row, before and independent of every other rule; no override exists):
#  The run date is today's date in -BusinessTimeZone, taken once when the run starts (kept across midnight).
#  PASSED          termination date is BEFORE the run date: the row is evaluated normally.
#  NOT_YET_PASSED  termination date is the run date or later: ClearancePath=EXCLUDED_FUTURE_TERMINATION, WouldClear=NO,
#                  no live read, no exception queue; listed in excluded-future-termination.csv. Re-run after the date.
#  MISSING/INVALID blank or not in -TerminationDateFormat: held (TERMINATION_DATE_MISSING / TERMINATION_DATE_INVALID).
#  -AllowedStatuses (including ACTIVE) never bypasses this rule. The result is only valid for DateCheckedOn: any
#  execution step must re-check the date itself on the day it runs.
#
# CONCURRENCY: a run folder is locked (run.lock) while a run uses it; a second run on the same folder stops.
#
# AD ROW = DISABLED only when ALL hold: ADMatchCount=1, ServersFailed=0, EvidenceStatus=AD_STATUS_OBSERVED,
#  VerifiedUtc and VerifiedBy present, ADStatus=DISABLED, UpstreamDisabled=YES, and ADEmployeeId (if the column
#  exists) equals the key.
#  NO_AD_ACCOUNT_FOUND only when ADMatchCount=0 AND ServersFailed=0 AND VerifiedUtc/VerifiedBy present
#   (a lookup with failed servers is AD_LOOKUP_INCOMPLETE, never "no account").
#  Several AD accounts (ADMatchCount>1): ADStatus and UpstreamDisabled may list one value per account separated by ';'.
#   Every account DISABLED/YES (and ServersFailed=0, attested) = MULTIPLE_AD_ALL_DISABLED; any ENABLED =
#   MULTIPLE_AD_ONE_ENABLED; per-account states not given = MULTIPLE_AD_ACCOUNTS.
#  Other states: AD_LOOKUP_INCOMPLETE, EVIDENCE_NOT_OBSERVED, EVIDENCE_NOT_ATTESTED, EMPLOYEE_ID_DISAGREES, ENABLED,
#  STATUS_UNCLEAR, MATCH_COUNT_UNREADABLE, NOT_IN_AD_EXPORT.

# IDENTITY JOIN: source EmployeeId = Okta profile.employeeNumber. Normalisation rule: leading/trailing whitespace is
#  trimmed; comparison is exact and case-sensitive; leading zeros are significant. No name, email, truncated ID or
#  row-order matching. The Okta index covers every user: the default listing (all statuses except DEPROVISIONED)
#  plus a search for status eq "DEPROVISIONED".
#
# CLEARANCE (technical only). The HR termination is the authority; AD is supporting evidence:
#  HR_TERMINATED / WouldClear=YES when ALL hold:
#   - termination date PASSED on this row and on every other row with the same employee ID;
#   - AD state DISABLED, MULTIPLE_AD_ALL_DISABLED or NO_AD_ACCOUNT_FOUND (note AD_DISABLED, ALL_AD_ACCOUNTS_DISABLED
#     or NO_AD_ACCOUNT). AD ENABLED / MULTIPLE_AD_ONE_ENABLED holds (AD_ENABLED; AD team follow-up). Unknown or
#     incomplete AD evidence holds;
#   - every Okta user carrying the employeeNumber was read live by full ID in this run without error, each read
#     returned the same ID and the same employeeNumber, and at least one is not DEPROVISIONED. Employee IDs are never
#     given to a different person, so EVERY live account with the number is the leaver's and all of them clear
#     (single match, DUPLICATE_ONE_LIVE, DUPLICATE_MULTIPLE_LIVE); each live status in -AllowedStatuses;
#   - no live account signed in during the last 30 days when the termination is older than 30 days
#     (held POSSIBLE_REHIRE_RECENT_SIGN_IN, queue possible-rehire: someone is still using it).
#  Accounts created or activated after the termination date get the NOTES CREATED_AFTER_TERMINATION /
#   ACTIVATED_AFTER_TERMINATION only: bulk imports create accounts for people who had already left, so these dates
#   are not rehire evidence on their own.
#  The clearance manifest has ONE ROW PER OKTA ACCOUNT (SourceRowKeys lists the source rows behind it).
#  -AllowedStatuses defaults to every Okta status except DEPROVISIONED. Cleared SUSPENDED users carry SUSPENDED_REVIEW.
#  ALREADY_ADDRESSED: every Okta user with the employeeNumber is DEPROVISIONED (ALREADY_DEPROVISIONED /
#   ALL_MATCHES_DEPROVISIONED). Not re-deactivated.
#  NO_OKTA_ACCOUNT: no Okta user carries the employeeNumber; nothing in Okta to act on. Residual risk = Okta users
#   with no employeeNumber (summary: OktaIndex.WithoutEmployeeNumber).
#  EXCLUDED_FUTURE_TERMINATION: see the termination date rule above.
#  HOLD: everything else, with HoldReasons. Missing evidence is never a pass.

# EVIDENCE FOR THE HELD ROWS (read-only, never clears anything by itself):
#  Every Okta user matching an employee ID whose every row has a passed date is read live (deprovisioned too).
#  OktaLiveIds lists the live accounts of duplicates. OktaProvider shows where each account is mastered (e.g. ACTIVE_DIRECTORY:domain),
#  which tells AD investigators which domain to search. Repeated source IDs are split into
#  SOURCE_ID_REPEATED_IDENTICAL (rows identical in every column) and SOURCE_ID_REPEATED_CONFLICTING.
#  Exception files carry blank Resolution, ResolvedBy, ResolvedOn, EvidenceRef columns for the investigators.
#  ADMIN ROLES: every clearance candidate's Okta admin roles are read (GET /users/{id}/roles, includes group-assigned
#   roles) unless -SkipAdminRoleCheck or -AdminEvidenceCsv is given (the export replaces the per-user read). Column AdminRoles = role types, NONE, or CHECK_FAILED_HTTP_x (non-fatal).
#   Cleared rows get the note ADMIN_ROLE when any role exists, ADMIN_NOT_CHECKED when the read failed.
#  SignInDaysAfterTermination: days between the termination date and the last sign-in, when the sign-in is later.
#   The summary buckets cleared rows into 1-3, 4-30 and 31+ days (31+ suggests a wrong date, a rehire or shared use).
#  The summary breaks down Okta users with no employeeNumber by status and by account source (credentials.provider).
#  Notes (not holds): AD_DISABLED, ALL_AD_ACCOUNTS_DISABLED, NO_AD_ACCOUNT, DUPLICATE_ONE_LIVE, DUPLICATE_MULTIPLE_LIVE,
#   SOURCE_ID_REPEATED_*, SIGNED_IN_AFTER_TERMINATION, NO_TIMESTAMP, SUSPENDED_REVIEW, ADMIN_ROLE, ADMIN, ADMIN_NOT_CHECKED. ExecutionEligible is NO on every row.
#
# RESUME: every stage checkpoints to the run folder. Re-run with -ResumeRunFolder <run folder> and the same input
#  files (hashes are checked) to continue. The Okta index continues from its saved page; live reads are reused only
#  when taken without error on the SAME business date, otherwise the user is read again (older reads stay in
#  live-reads.csv as history). A live read from an earlier business date never supports clearance (LIVE_READ_STALE).
#  Only rows whose termination date PASSED are read live. Classification is always rebuilt from the saved data.
#
# OUTPUT (run folder, access restricted to the current user on Windows):
#  all-rows.csv, clearance-manifest.csv (one row per Okta account to clear), already-deprovisioned.csv,
#  excluded-future-termination.csv, ad-team-followup.csv (AD still enabled; cleared with no AD account),
#  exceptions\<queue>.csv (with Owner and NextStep), summary.json (restricted, includes file hashes),
#  aggregate-summary.txt (counts only, no identifiers; safe to share), okta-index.csv, live-reads.csv, run.json.
[CmdletBinding()]
param(
 [Parameter(Mandatory=$true)][string]$TerminationCsv,
 [Parameter(Mandatory=$true)][string]$AdEvidenceCsv,
 [Parameter(Mandatory=$true)][string]$OktaUrl,
 [Parameter(Mandatory=$true)][string]$ExpectedOrgId,
 [Parameter(Mandatory=$true)][string]$BusinessTimeZone,
 [Parameter(Mandatory=$true)][string]$TerminationDateFormat,
 [string]$OutputRoot='',
 [string]$ResumeRunFolder='',
 [string]$EmployeeIdColumn='EmployeeId',
 [string]$TerminationDateColumn='TerminationDate',
 [string]$AdEmployeeIdColumn='EmployeeId',
 [string]$AllowedStatuses='ACTIVE,PASSWORD_EXPIRED,PROVISIONED,STAGED,RECOVERY,LOCKED_OUT,SUSPENDED',
 [string]$AdminEvidenceCsv='',
 [string]$AdminEvidenceIdColumn='UserId',
 [string]$AdMultiAccountCsv='',
 [switch]$CaptureAccess,
 [switch]$SkipAdminRoleCheck,
 [switch]$ReuseSameDayIndex,
 [ValidateRange(10,3000)][int]$MaxRequestsPerMinute=300,
 [ValidateRange(1,10000000)][int]$EstimatedUsers=125000
)
$ErrorActionPreference='Stop';Set-StrictMode -Version 2
$Version='1.7'
$IdPattern='^00u[A-Za-z0-9]{17}$'
if(-not $OutputRoot){$OutputRoot=Join-Path $env:USERPROFILE 'OktaLeaverReconcile'}

function Step([string]$Msg){Write-Host ('[{0}] {1}' -f (Get-Date).ToString('HH:mm:ss'),$Msg)}
function Get-Prop($Obj,[string]$Name){
 if($null -eq $Obj){return $null}
 if($Obj -is [Collections.IDictionary]){if($Obj.Contains($Name)){return $Obj[$Name]};return $null}
 $p=$Obj.PSObject.Properties[$Name];if($null -eq $p){return $null};return $p.Value
}
function Get-Columns($Rows){if(@($Rows).Count -lt 1){return @()};return @($Rows[0].PSObject.Properties.Name)}
function New-Map{return [Collections.Hashtable]::new([StringComparer]::Ordinal)}
function Get-Text($Obj,[string]$Name){$v=Get-Prop $Obj $Name;if($null -eq $v){return ''};return ([string]$v).Trim()}
function ConvertTo-IsoText($Value){
 if($null -eq $Value){return ''}
 if($Value -is [datetime]){return ([DateTimeOffset]$Value).UtcDateTime.ToString('yyyy-MM-ddTHH:mm:ss.fffZ')}
 return [string]$Value
}
function ConvertTo-UtcDay($Value){
 if($null -eq $Value -or [string]$Value -eq ''){return $null}
 try{
  if($Value -is [datetime]){return ([DateTimeOffset]$Value).UtcDateTime.Date}
  return [DateTimeOffset]::Parse([string]$Value,[Globalization.CultureInfo]::InvariantCulture).UtcDateTime.Date
 }catch{return $null}
}
function ConvertTo-TermDay([string]$Text){
 $t=$Text.Trim();if(-not $t){return $null}
 $d=[datetime]::MinValue
 if([datetime]::TryParseExact($t,$script:dateFormats,[Globalization.CultureInfo]::InvariantCulture,[Globalization.DateTimeStyles]::None,[ref]$d)){return $d.Date}
 return $null
}
function Get-BusinessToday{if($null -eq $script:sessionDay){$script:sessionDay=[TimeZoneInfo]::ConvertTimeFromUtc([DateTime]::UtcNow,$script:tz).Date};return $script:sessionDay}
function ConvertTo-BusinessDay([string]$UtcText){
 if(-not $UtcText){return $null}
 try{$u=[DateTimeOffset]::Parse($UtcText,[Globalization.CultureInfo]::InvariantCulture).UtcDateTime;return [TimeZoneInfo]::ConvertTimeFromUtc($u,$script:tz).Date}catch{return $null}
}
function Get-DateCheck([string]$Text,[datetime]$Today){
 if(-not $Text.Trim()){return [pscustomobject]@{Check='MISSING';Day=$null}}
 $d=ConvertTo-TermDay $Text
 if($null -eq $d){return [pscustomobject]@{Check='INVALID';Day=$null}}
 if($d -lt $Today){return [pscustomobject]@{Check='PASSED';Day=$d}}
 return [pscustomobject]@{Check='NOT_YET_PASSED';Day=$d}
}
function Get-IdDateCheck([string]$Id,[datetime]$Today){
 # PASSED only when every source row for the ID has a passed date; NOT_YET_PASSED if any row is not yet passed.
 $all=$true;$future=$false
 foreach($t in $srcDates[$Id]){$c=(Get-DateCheck $t $Today).Check;if($c -ne 'PASSED'){$all=$false};if($c -eq 'NOT_YET_PASSED'){$future=$true}}
 if($all){return 'PASSED'};if($future){return 'NOT_YET_PASSED'};return 'NOT_ALL_PASSED'
}
function Format-Span([double]$Seconds){
 if($Seconds -lt 0 -or [double]::IsNaN($Seconds) -or [double]::IsInfinity($Seconds)){return '--:--:--'}
 $t=[TimeSpan]::FromSeconds($Seconds);return ('{0:00}:{1:00}:{2:00}' -f [Math]::Floor($t.TotalHours),$t.Minutes,$t.Seconds)
}
function Read-InputCsv([string]$Path,[string]$Label){
 if(-not(Test-Path -LiteralPath $Path -PathType Leaf)){throw "STOP: $Label not found"}
 $rows=@(Import-Csv -LiteralPath $Path)
 if($rows.Count -lt 1){throw "STOP: $Label is empty"}
 return ,$rows
}
function Get-Sha256([string]$Path){return (Get-FileHash -LiteralPath $Path -Algorithm SHA256).Hash}
function Save-Json($Obj,[string]$Path){
 $tmp=$Path+'.tmp'
 ($Obj|ConvertTo-Json -Depth 6)|Set-Content -LiteralPath $tmp -Encoding UTF8
 Move-Item -LiteralPath $tmp -Destination $Path -Force
}
function Add-CsvRows($Rows,[string]$Path){if($null -ne $Rows -and $Rows.Count -gt 0){$Rows|Export-Csv -LiteralPath $Path -NoTypeInformation -Encoding UTF8 -Append}}

# ================= Phase 1: validate inputs offline (before any network call) =================
Step "Okta leaver reconciliation v$Version (read-only) starting"
Step 'Reading the termination report'
$term=Read-InputCsv $TerminationCsv 'Termination report'
$tcols=Get-Columns $term
if($tcols -notcontains $EmployeeIdColumn){throw "STOP: termination report has no '$EmployeeIdColumn' column (use -EmployeeIdColumn)"}
if($tcols -notcontains $TerminationDateColumn){throw "STOP: termination report has no '$TerminationDateColumn' column (use -TerminationDateColumn). Termination dates are required."}
$script:sessionDay=$null
$tz=$null;try{$tz=[TimeZoneInfo]::FindSystemTimeZoneById($BusinessTimeZone)}catch{}
if($null -eq $tz){throw "STOP: -BusinessTimeZone '$BusinessTimeZone' is not a known time zone ID (example: 'Eastern Standard Time')"}
$null=Get-BusinessToday  # business day is fixed once, at start: a run that crosses midnight keeps one date
$dateFormats=[string[]]@($TerminationDateFormat -split ';'|ForEach-Object{$_.Trim()}|Where-Object{$_})
if($dateFormats.Count -lt 1){throw 'STOP: -TerminationDateFormat is empty'}
$srcCount=New-Map;$srcBlank=0;$srcDates=New-Map;$srcSig=New-Map
foreach($r in $term){
 $e=Get-Text $r $EmployeeIdColumn;if(-not $e){$srcBlank++;continue};if(-not $srcDates.ContainsKey($e)){$srcDates[$e]=New-Object 'System.Collections.Generic.List[string]'};$srcDates[$e].Add((Get-Text $r $TerminationDateColumn))
 $sig=(@($tcols|ForEach-Object{[string]$r.$_}) -join [char]31)
 if($srcCount.ContainsKey($e)){$srcCount[$e]++;if($srcSig[$e] -cne $sig){$srcSig[$e]=$null}}else{$srcCount[$e]=1;$srcSig[$e]=$sig}
}
if($srcCount.Count -lt 1){throw 'STOP: termination report has no employee IDs'}

Step 'Reading the AD evidence file'
$adRows=Read-InputCsv $AdEvidenceCsv 'AD evidence file'
$acols=Get-Columns $adRows
foreach($c in @($AdEmployeeIdColumn,'ADMatchCount','ADStatus','UpstreamDisabled','ServersFailed','EvidenceStatus','VerifiedUtc','VerifiedBy')){if($acols -notcontains $c){throw "STOP: AD evidence file has no '$c' column"}}
$hasAdObserved=($acols -contains 'ADEmployeeId' -and $AdEmployeeIdColumn -ne 'ADEmployeeId')
$objCol='';foreach($c in @('ADObjectId','ObjectGUID')){if(-not $objCol -and $acols -contains $c){$objCol=$c}}
$domCol='';foreach($c in @('ADDomain','Domain')){if(-not $domCol -and $acols -contains $c){$domCol=$c}}
$adMap=New-Map
foreach($r in $adRows){
 $k=Get-Text $r $AdEmployeeIdColumn
 if(-not $k){throw 'STOP: AD evidence file has a row with a blank employee ID'}
 if($adMap.ContainsKey($k)){throw 'STOP: AD evidence file lists the same employee ID twice'}
 $n=-1;$okN=[int]::TryParse((Get-Text $r 'ADMatchCount'),[ref]$n)
 $st=(Get-Text $r 'ADStatus').ToUpperInvariant();$up=(Get-Text $r 'UpstreamDisabled').ToUpperInvariant()
 $state=$(
  if(-not $okN -or $n -lt 0){'MATCH_COUNT_UNREADABLE'}
  elseif($n -gt 5){'PLACEHOLDER_ID_SUSPECTED'}
  elseif((Get-Text $r 'ServersFailed') -ne '0'){'AD_LOOKUP_INCOMPLETE'}
  elseif($n -eq 0){if(-not (Get-Text $r 'VerifiedUtc') -or -not (Get-Text $r 'VerifiedBy')){'EVIDENCE_NOT_ATTESTED'}else{'NO_AD_ACCOUNT_FOUND'}}
  elseif($n -gt 1){
   $sts=@($st -split ';'|ForEach-Object{$_.Trim()});$ups=@($up -split ';'|ForEach-Object{$_.Trim()})
   if(@($sts|Where-Object{$_ -eq 'ENABLED'}).Count -gt 0 -or @($ups|Where-Object{$_ -eq 'NO'}).Count -gt 0){'MULTIPLE_AD_ONE_ENABLED'}
   elseif($sts.Count -eq $n -and @($sts|Where-Object{$_ -ne 'DISABLED'}).Count -eq 0 -and ($ups.Count -eq $n -or $ups.Count -eq 1) -and @($ups|Where-Object{$_ -ne 'YES'}).Count -eq 0 -and (Get-Text $r 'EvidenceStatus') -ceq 'AD_STATUS_OBSERVED' -and (Get-Text $r 'VerifiedUtc') -and (Get-Text $r 'VerifiedBy')){'MULTIPLE_AD_ALL_DISABLED'}
   else{'MULTIPLE_AD_ACCOUNTS'}
  }
  elseif((Get-Text $r 'EvidenceStatus') -cne 'AD_STATUS_OBSERVED'){'EVIDENCE_NOT_OBSERVED'}
  elseif(-not (Get-Text $r 'VerifiedUtc') -or -not (Get-Text $r 'VerifiedBy')){'EVIDENCE_NOT_ATTESTED'}
  elseif($hasAdObserved -and (Get-Text $r 'ADEmployeeId') -cne $k){'EMPLOYEE_ID_DISAGREES'}
  elseif($st -eq 'DISABLED' -and $up -eq 'YES'){'DISABLED'}
  elseif($st -eq 'ENABLED' -or $up -eq 'NO'){'ENABLED'}
  else{'STATUS_UNCLEAR'})
 $adMap[$k]=[pscustomobject]@{State=$state;MatchCount=(Get-Text $r 'ADMatchCount');ObjectId=$(if($objCol){Get-Text $r $objCol}else{''});Domain=$(if($domCol){Get-Text $r $domCol}else{''});VerifiedUtc=(Get-Text $r 'VerifiedUtc')}
}
$adNotInSource=0;foreach($k in $adMap.Keys){if(-not $srcCount.ContainsKey($k)){$adNotInSource++}}
$srcNotInAd=0;foreach($k in $srcCount.Keys){if(-not $adMap.ContainsKey($k)){$srcNotInAd++}}

$admin=$null
if($AdminEvidenceCsv){
 $rows=Read-InputCsv $AdminEvidenceCsv 'Admin evidence file'
 if((Get-Columns $rows) -notcontains $AdminEvidenceIdColumn){throw "STOP: admin evidence file has no '$AdminEvidenceIdColumn' column (use -AdminEvidenceIdColumn)"}
 $admin=New-Map;$bad=0
 foreach($r in $rows){$v=Get-Text $r $AdminEvidenceIdColumn;if($v -cmatch $IdPattern){$admin[$v]=$true}elseif($v){$bad++}}
 if($bad -gt 0 -or $admin.Count -lt 1){throw 'STOP: admin evidence file must contain only full 20-character Okta user IDs'}
}
$multi=New-Map;$multiUsed=0
if($AdMultiAccountCsv){
 Step 'Reading the multi-AD lookup'
 $rows=Read-InputCsv $AdMultiAccountCsv 'Multi-AD lookup file'
 $mc=Get-Columns $rows
 foreach($c in @('EmployeeId','AccountsFound','Pattern','State','LookupComplete','LookupUtc')){if($mc -notcontains $c){throw "STOP: multi-AD lookup file has no '$c' column (it must be multi-ad-employees.csv from Get-MultiAdAccounts.ps1 v1.7 or later)"}}
 foreach($r in $rows){$k=Get-Text $r 'EmployeeId';if($k){$multi[$k]=$r}}
}
$okStatuses=@($AllowedStatuses -split '[,;\s]+'|Where-Object{$_}|ForEach-Object{$_.ToUpperInvariant()})
if($okStatuses.Count -lt 1){throw 'STOP: -AllowedStatuses is empty'}
if($okStatuses -contains 'DEPROVISIONED'){throw 'STOP: DEPROVISIONED cannot be an allowed status'}
$knownStatuses=@('ACTIVE','PASSWORD_EXPIRED','PROVISIONED','STAGED','RECOVERY','LOCKED_OUT','SUSPENDED')
foreach($st in $okStatuses){if($knownStatuses -notcontains $st){throw "STOP: -AllowedStatuses contains '$st', which is not an Okta user status (valid: $($knownStatuses -join ','))"}}

Step 'Fingerprinting the input files'
$hashes=[ordered]@{TerminationCsv=(Get-Sha256 $TerminationCsv);AdEvidenceCsv=(Get-Sha256 $AdEvidenceCsv);AdminEvidenceCsv=$(if($AdminEvidenceCsv){Get-Sha256 $AdminEvidenceCsv}else{''});AdMultiAccountCsv=$(if($AdMultiAccountCsv){Get-Sha256 $AdMultiAccountCsv}else{''})}

# ================= Org pin =================
$u=[uri]$OktaUrl;if($u.Scheme -ne 'https' -or $u.AbsolutePath -ne '/' -or $u.Query){throw 'STOP: -OktaUrl must be the bare https base URL'}
[Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12
Step "Checking the Okta org at $OktaUrl (waits up to 45 seconds)"
$org=$null;try{$org=Invoke-RestMethod -Method GET -Uri ($OktaUrl.TrimEnd('/')+'/.well-known/okta-organization') -TimeoutSec 45}catch{throw "STOP: could not reach the Okta org at $OktaUrl ($($_.Exception.Message)). Check the URL and that this PC can reach it."}
Step 'Okta org confirmed'
if([string]$(Get-Prop $org 'id') -cne $ExpectedOrgId){throw 'STOP: org pin mismatch'}
$base=([string]$org._links.organization.href).TrimEnd('/');$origin=([uri]$base).Authority

# ================= Run folder (new or resumed) =================
$isWin=($env:OS -eq 'Windows_NT')
if($ResumeRunFolder){
 if(-not(Test-Path -LiteralPath $ResumeRunFolder -PathType Container)){throw 'STOP: -ResumeRunFolder not found'}
 $run=(Resolve-Path -LiteralPath $ResumeRunFolder).ProviderPath
 $runMeta=Get-Content -LiteralPath (Join-Path $run 'run.json') -Raw|ConvertFrom-Json
 if([string]$runMeta.ExpectedOrgId -cne $ExpectedOrgId){throw 'STOP: resume folder belongs to a different org'}
 if([string]$runMeta.Version -ne $Version){throw "STOP: this run folder was made by version $($runMeta.Version); start a new run with version $Version"}
 foreach($k in @('TerminationCsv','AdEvidenceCsv','AdminEvidenceCsv','AdMultiAccountCsv')){if([string]$(Get-Prop $runMeta.InputSha256 $k) -cne [string]$hashes[$k]){throw "STOP: $k differs from the file used when this run started (hash mismatch)"}}
 Write-Host "Resuming run folder $run"
}else{
 if(-not(Test-Path -LiteralPath $OutputRoot)){New-Item -ItemType Directory -Path $OutputRoot -Force|Out-Null}
 $run=Join-Path $OutputRoot ('run-'+[DateTime]::UtcNow.ToString('yyyyMMdd-HHmmss'))
 New-Item -ItemType Directory -Path $run|Out-Null
 if($isWin){& icacls.exe $run /inheritance:r /grant:r ("$env:USERDOMAIN\$env:USERNAME"+':(OI)(CI)F')|Out-Null;if($LASTEXITCODE -ne 0){throw 'STOP: could not restrict access to the run folder'}}
 $runMeta=[ordered]@{Version=$Version;CreatedUtc=[DateTime]::UtcNow.ToString('o');Operator="$env:USERDOMAIN\$env:USERNAME";Computer=$env:COMPUTERNAME;OktaUrl=$OktaUrl;ExpectedOrgId=$ExpectedOrgId;InputSha256=$hashes}
 Save-Json $runMeta (Join-Path $run 'run.json')
}
$runLock=$null
try{$runLock=New-Object IO.FileStream((Join-Path $run 'run.lock'),[IO.FileMode]::OpenOrCreate,[IO.FileAccess]::ReadWrite,[IO.FileShare]::None,1,[IO.FileOptions]::DeleteOnClose)}catch{}
if($null -eq $runLock){throw 'STOP: another reconciliation is already using this run folder (run.lock is held). Let it finish first.'}
try{
New-Item -ItemType Directory -Path (Join-Path $run 'exceptions') -Force|Out-Null

# ================= Token and guarded GET =================
Step "Run folder: $run"
Write-Host 'Paste the read-only API token and press Enter. Nothing shows while you type or paste.' -ForegroundColor Yellow
$secure=Read-Host 'Token' -AsSecureString
$ptr=[Runtime.InteropServices.Marshal]::SecureStringToBSTR($secure)
try{$token=[Runtime.InteropServices.Marshal]::PtrToStringBSTR($ptr)}finally{[Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr)}
if(-not $token){throw 'STOP: empty token'}
$headers=@{Authorization='SSWS '+$token;Accept='application/json'};$token=$null

$script:gapMs=[Math]::Ceiling(60000/$MaxRequestsPerMinute)
$script:reqClock=[Diagnostics.Stopwatch]::StartNew();$script:lastReqMs=-1000000;$script:requests=0
function Get-Header($Resp,[string]$Name){
 $v=$null;try{$v=$Resp.Headers[$Name]}catch{return ''}
 if($null -eq $v){return ''};if($v -is [array]){return ($v -join ',')};return [string]$v
}
function Get-Read([string]$Url,[switch]$Allow404){
 $uri=[uri]$Url;$path=$uri.AbsolutePath
 $allowed=($path -ceq '/api/v1/users' -or $path -cmatch '^/api/v1/users/00u[A-Za-z0-9]{17}(?:/(?:groups|appLinks|roles))?$')
 if($uri.Scheme -ne 'https' -or $uri.Authority -ine $script:origin -or -not $allowed){throw 'Blocked GET endpoint'}
 for($attempt=1;$attempt -le 6;$attempt++){
  $wait=$script:gapMs-($script:reqClock.ElapsedMilliseconds-$script:lastReqMs);if($wait -gt 0){Start-Sleep -Milliseconds $wait}
  $script:lastReqMs=$script:reqClock.ElapsedMilliseconds;$script:requests++
  try{
   $response=Invoke-WebRequest -Method GET -Uri $Url -Headers $script:headers -UseBasicParsing -TimeoutSec 60 -ErrorAction Stop
   $data=$null;if($response.Content){$data=ConvertFrom-Json -InputObject $response.Content}
   $remaining=Get-Header $response 'X-Rate-Limit-Remaining';$limit=Get-Header $response 'X-Rate-Limit-Limit';$reset=Get-Header $response 'X-Rate-Limit-Reset'
   $rem=0L;$lim=0L;$rst=0L
   if([long]::TryParse($remaining,[ref]$rem) -and [long]::TryParse($limit,[ref]$lim) -and [long]::TryParse($reset,[ref]$rst) -and $lim -gt 0 -and $rem -le [Math]::Max(2,[Math]::Floor($lim/10))){
    $s=[Math]::Max(1,[Math]::Min(120,$rst-[DateTimeOffset]::UtcNow.ToUnixTimeSeconds()+1));Step "Okta rate limit nearly used ($rem of $lim left); pausing ${s}s, then continuing";Start-Sleep -Seconds $s
   }
   return [pscustomobject]@{Status=[int]$response.StatusCode;Data=$data;Link=(Get-Header $response 'Link')}
  }catch{
   $response=$null;if($null -ne $_.Exception.PSObject.Properties['Response']){$response=$_.Exception.Response}
   $status=0;if($null -ne $response){try{$status=[int]$response.StatusCode}catch{}}
   if($Allow404 -and $status -eq 404){return [pscustomobject]@{Status=404;Data=$null;Link=''}}
   if($attempt -eq 6 -or ($status -ne 0 -and $status -ne 408 -and $status -ne 429 -and $status -lt 500)){throw "HTTP_$status"}
   $delay=[Math]::Min(120,5*$attempt*$attempt)
   if($status -eq 429 -and $null -ne $response){$rs=0L;if([long]::TryParse((Get-Header $response 'X-Rate-Limit-Reset'),[ref]$rs) -and $rs -gt 0){$delay=[Math]::Max(2,[Math]::Min(600,$rs-[DateTimeOffset]::UtcNow.ToUnixTimeSeconds()+2))}}
   Write-Warning "GET HTTP $status; retry $attempt of 5 in ${delay}s";Start-Sleep -Seconds $delay
  }
 }
}
function Get-NextLink([string]$Link){
 foreach($part in ($Link -split ',')){$m=[regex]::Match($part,'<([^>]+)>\s*;\s*rel="?next"?');if($m.Success){return $m.Groups[1].Value}}
 return ''
}
$phaseTimes=[ordered]@{}

# ================= Phase 3a: Okta index (checkpointed) =================
function Find-SameDayIndex{
 # A finished index from another run folder of this same org, finished on this business day, same columns.
 $want='Id,EmployeeNumber,Status,ProviderType,LastLogin,StatusChanged,Listing'
 foreach($d in @(Get-ChildItem -LiteralPath (Split-Path -Parent $run) -Directory -Filter 'run-*'|Where-Object{$_.FullName -ne $run}|Sort-Object Name -Descending)){
  $rj=Join-Path $d.FullName 'run.json';$cj=Join-Path $d.FullName 'okta-index-checkpoint.json';$cv=Join-Path $d.FullName 'okta-index.csv'
  if(-not((Test-Path -LiteralPath $rj) -and (Test-Path -LiteralPath $cj) -and (Test-Path -LiteralPath $cv))){continue}
  try{$m=Get-Content -LiteralPath $rj -Raw|ConvertFrom-Json;$c=Get-Content -LiteralPath $cj -Raw|ConvertFrom-Json}catch{continue}
  if([string]$m.ExpectedOrgId -cne $ExpectedOrgId -or ([string]$m.OktaUrl).TrimEnd('/') -ne $OktaUrl.TrimEnd('/')){continue}
  if([string]$c.Stage -ne 'DONE' -or -not [string]$c.FinishedUtc){continue}
  if((ConvertTo-BusinessDay ([string]$c.FinishedUtc)) -ne (Get-BusinessToday)){continue}
  $h=Get-Content -LiteralPath $cv -TotalCount 1;$h=[string]$h;if(($h -replace '"','') -ne $want){continue}
  return [pscustomobject]@{Folder=$d.FullName;Csv=$cv;Sha=(Get-Sha256 $cv);Rows=$c.Rows;Pages=$c.Pages;Started=[string]$c.StartedUtc;Finished=[string]$c.FinishedUtc}
 }
 return $null
}
$idxCsv=Join-Path $run 'okta-index.csv';$ckp=Join-Path $run 'okta-index-checkpoint.json'
$deprovUrl=$base+'/api/v1/users?search='+[uri]::EscapeDataString('status eq "DEPROVISIONED"')+'&limit=200'
if(Test-Path -LiteralPath $ckp){$ix=Get-Content -LiteralPath $ckp -Raw|ConvertFrom-Json}
elseif($ReuseSameDayIndex -and ($src=Find-SameDayIndex)){
 Step ("Reusing today's Okta index from {0} (finished {1}, {2:N0} users); every account is still read live before it can clear" -f $src.Folder,$src.Finished,[long]$src.Rows)
 Copy-Item -LiteralPath $src.Csv -Destination $idxCsv
 if((Get-Sha256 $idxCsv) -ne $src.Sha){throw 'STOP: copied Okta index does not match its source (hash mismatch)'}
 $ix=[pscustomobject]@{Stage='DONE';NextUrl='';Pages=[long]$src.Pages;Rows=[long]$src.Rows;StartedUtc=$src.Started;FinishedUtc=$src.Finished;ReusedFrom=$src.Folder;ReusedSha256=$src.Sha};Save-Json $ix $ckp
 $runMeta=Get-Content -LiteralPath (Join-Path $run 'run.json') -Raw|ConvertFrom-Json;$runMeta|Add-Member -NotePropertyName IndexReusedFrom -NotePropertyValue $src.Folder -Force;$runMeta|Add-Member -NotePropertyName IndexReusedFinishedUtc -NotePropertyValue $src.Finished -Force;Save-Json $runMeta (Join-Path $run 'run.json')
}
else{$ix=[pscustomobject]@{Stage='LIST_NON_DEPROVISIONED';NextUrl=($base+'/api/v1/users?limit=200');Pages=0;Rows=0;StartedUtc=[DateTime]::UtcNow.ToString('o');FinishedUtc=''};Save-Json $ix $ckp}
$clock=[Diagnostics.Stopwatch]::StartNew();$rowsAtStart=[long]$ix.Rows;$visited=@{}
if($ix.Stage -ne 'DONE'){Write-Host "Building Okta index (resuming at page $($ix.Pages + 1), stage $($ix.Stage))"}else{Write-Host "Okta index already complete (finished $($ix.FinishedUtc))"}
while($ix.Stage -ne 'DONE'){
 $url=[string]$ix.NextUrl
 if($visited.ContainsKey($url)){throw 'STOP: Okta returned a repeated page link'};$visited[$url]=$true
 if([long]$ix.Pages -ge 20000){throw 'STOP: page limit reached'}
 try{$resp=Get-Read $url}catch{if($_.Exception.Message -like 'HTTP_*'){throw "STOP: Okta listing failed ($($_.Exception.Message)). Progress is saved; re-run with -ResumeRunFolder `"$run`""};throw}
 $page=New-Object 'System.Collections.Generic.List[object]'
 foreach($x in @($resp.Data)){
  if($null -eq $x){continue}
  $page.Add([pscustomobject]@{Id=[string]$(Get-Prop $x 'id');EmployeeNumber=([string]$(Get-Prop (Get-Prop $x 'profile') 'employeeNumber')).Trim();Status=[string]$(Get-Prop $x 'status');ProviderType=[string]$(Get-Prop (Get-Prop (Get-Prop $x 'credentials') 'provider') 'type');LastLogin=(ConvertTo-IsoText (Get-Prop $x 'lastLogin'));StatusChanged=(ConvertTo-IsoText (Get-Prop $x 'statusChanged'));Listing=[string]$ix.Stage})
 }
 Add-CsvRows $page $idxCsv
 $next=Get-NextLink $resp.Link
 $ix.Pages=[long]$ix.Pages+1;$ix.Rows=[long]$ix.Rows+$page.Count
 if($next){$ix.NextUrl=$next}
 elseif($ix.Stage -eq 'LIST_NON_DEPROVISIONED'){$ix.Stage='LIST_DEPROVISIONED';$ix.NextUrl=$deprovUrl}
 else{$ix.Stage='DONE';$ix.NextUrl='';$ix.FinishedUtc=[DateTime]::UtcNow.ToString('o')}
 Save-Json $ix $ckp
 $sessionRows=[long]$ix.Rows-$rowsAtStart;$el=$clock.Elapsed.TotalSeconds
 $eta=$(if($sessionRows -gt 0){([Math]::Max(0,$EstimatedUsers-[long]$ix.Rows))*$el/$sessionRows}else{-1})
 Write-Progress -Activity 'Okta index (read-only)' -Status ("{0:N0} users, page {1}, {2} | elapsed {3} | ETA ~{4}" -f [long]$ix.Rows,$ix.Pages,$ix.Stage,(Format-Span $el),(Format-Span $eta)) -PercentComplete ([Math]::Min(99,100*[long]$ix.Rows/$EstimatedUsers))
 if(([long]$ix.Pages % 25) -eq 0){Step ("Okta index: {0:N0} of ~{1:N0} users, elapsed {2}, ETA ~{3}" -f [long]$ix.Rows,$EstimatedUsers,(Format-Span $el),(Format-Span $eta))}
}
Write-Progress -Activity 'Okta index (read-only)' -Completed
$phaseTimes.Index=Format-Span $clock.Elapsed.TotalSeconds
if(-not(Test-Path -LiteralPath $idxCsv)){throw 'STOP: Okta index is empty'}

# ================= Phase 3b: join (offline) =================
Step 'Okta index complete; loading it into memory (can take a minute or two)'
Step $(if($AdminEvidenceCsv){'Admin roles: taken from the supplied admin export (no per-user role reads)'}elseif($SkipAdminRoleCheck){'Admin roles: per-user check skipped (cleared rows will note ADMIN_NOT_CHECKED)'}else{'Admin roles: read per cleared candidate'})
$byId=New-Map;$badIds=0
Import-Csv -LiteralPath $idxCsv|ForEach-Object{if($_.Id -cnotmatch $IdPattern){$badIds++;return};$byId[$_.Id]=$_}
if($badIds -gt 0){Write-Warning "$badIds index rows had an ID that is not a full 20-character Okta user ID; excluded from matching"}
$byEmp=New-Map;$noEmp=0;$deprovCount=0;$noEmpStatus=New-Object 'System.Collections.Generic.List[string]';$noEmpSource=New-Object 'System.Collections.Generic.List[string]'
foreach($v in $byId.Values){
 if($v.Status -eq 'DEPROVISIONED'){$deprovCount++}
 $e=([string]$v.EmployeeNumber).Trim();if(-not $e){$noEmp++;$noEmpStatus.Add([string]$v.Status);$noEmpSource.Add($(if($v.ProviderType){[string]$v.ProviderType}else{'UNKNOWN'}));continue}
 if(-not $byEmp.ContainsKey($e)){$byEmp[$e]=New-Object 'System.Collections.Generic.List[object]'}
 $byEmp[$e].Add($v)
}
$sharedEmp=0;foreach($k in $byEmp.Keys){if($byEmp[$k].Count -gt 1){$sharedEmp++}}

# ================= Phase 3c: live read of clearance candidates (checkpointed) =================
$liveCsv=Join-Path $run 'live-reads.csv'
$live=New-Map
if(Test-Path -LiteralPath $liveCsv){Import-Csv -LiteralPath $liveCsv|ForEach-Object{$live[$_.OktaUserId]=$_}}
$targets=New-Object 'System.Collections.Generic.List[object]';$readDay=Get-BusinessToday;$notYet=0
foreach($e in $srcCount.Keys){
 $chk=Get-IdDateCheck $e $readDay
 if($chk -eq 'NOT_YET_PASSED'){$notYet++;continue}
 if($chk -ne 'PASSED'){continue}
 if(-not $byEmp.ContainsKey($e)){continue}
 if($byEmp[$e].Count -gt 5){continue}
 foreach($c in $byEmp[$e].ToArray()){
  if($live.ContainsKey($c.Id) -and -not $live[$c.Id].ReadError -and (ConvertTo-BusinessDay $live[$c.Id].ReadUtc) -ge $readDay){continue}
  $cand=($c.Status -ne 'DEPROVISIONED')
  $targets.Add([pscustomobject]@{Id=$c.Id;Capture=$cand;Roles=($cand -and -not $SkipAdminRoleCheck -and -not $AdminEvidenceCsv)})
 }
}
Step ("Live reads needed this session: {0:N0} (skipped, termination date not yet passed: {1:N0})" -f $targets.Count,$notYet)
$clock=[Diagnostics.Stopwatch]::StartNew();$streak=0
for($i=0;$i -lt $targets.Count;$i++){
 $id=$targets[$i].Id
 $res=[ordered]@{OktaUserId=$id;ReadUtc=[DateTime]::UtcNow.ToString('o');LiveId='';LiveEmployeeNumber='';LiveStatus='';LastLogin='';Created='';Activated='';ProviderType='';ProviderName='';AdminRoles='';AppLinkCount='';OktaGroupCount='';OktaGroupIds='';ReadError=''}
 try{
  $r=Get-Read ($base+'/api/v1/users/'+$id) -Allow404
  if($r.Status -eq 404){$res.LiveStatus='NOT_FOUND'}
  else{
   $res.LiveId=[string]$(Get-Prop $r.Data 'id');$res.LiveEmployeeNumber=([string]$(Get-Prop (Get-Prop $r.Data 'profile') 'employeeNumber')).Trim()
   $res.LiveStatus=[string]$(Get-Prop $r.Data 'status');$res.LastLogin=ConvertTo-IsoText (Get-Prop $r.Data 'lastLogin');$res.Created=ConvertTo-IsoText (Get-Prop $r.Data 'created');$res.Activated=ConvertTo-IsoText (Get-Prop $r.Data 'activated')
   $prov=Get-Prop (Get-Prop $r.Data 'credentials') 'provider';$res.ProviderType=[string]$(Get-Prop $prov 'type');$res.ProviderName=[string]$(Get-Prop $prov 'name')
   if($targets[$i].Roles){
    try{$rr=Get-Read ($base+'/api/v1/users/'+$id+'/roles');$types=@(@($rr.Data)|Where-Object{$null -ne $_}|ForEach-Object{$t=[string]$(Get-Prop $_ 'type');$l=[string]$(Get-Prop $_ 'label');if($t -eq 'CUSTOM' -and $l){'CUSTOM:'+$l}else{$t}}|Sort-Object -Unique);$res.AdminRoles=$(if($types.Count -gt 0){$types -join ';'}else{'NONE'})}
    catch{$m2=$_.Exception.Message;if($m2 -eq 'HTTP_401'){throw};if($m2 -notlike 'HTTP_*'){throw};$res.AdminRoles='CHECK_FAILED_'+$m2}
   }
   if($CaptureAccess -and $targets[$i].Capture){
    $links=@((Get-Read ($base+'/api/v1/users/'+$id+'/appLinks')).Data)
    $res.AppLinkCount=@($links|Where-Object{$null -ne $_ -and (Get-Prop $_ 'appInstanceId')}|ForEach-Object{Get-Prop $_ 'appInstanceId'}|Sort-Object -Unique).Count
    $gids=New-Object 'System.Collections.Generic.List[string]';$next=$base+'/api/v1/users/'+$id+'/groups?limit=200';$gp=0
    while($next){$gp++;if($gp -gt 50){throw 'HTTP_PAGINATION_LIMIT'};$gr=Get-Read $next;foreach($g in @($gr.Data)){if($null -ne $g -and (Get-Prop $g 'type') -eq 'OKTA_GROUP'){$gids.Add([string]$(Get-Prop $g 'id'))}};$next=Get-NextLink $gr.Link}
    $res.OktaGroupCount=$gids.Count;$res.OktaGroupIds=($gids -join ';')
   }
  }
  $streak=0
 }catch{
  $m=$_.Exception.Message
  if($m -eq 'HTTP_401'){throw "STOP: token rejected (HTTP 401). Progress is saved; re-run with -ResumeRunFolder `"$run`""}
  if($m -notlike 'HTTP_*'){throw}
  $res.ReadError='READ_ERROR_'+$m;$streak++
 }
 $obj=[pscustomobject]$res;Add-CsvRows @($obj) $liveCsv;$live[$id]=$obj
 if($streak -ge 10){throw "STOP: 10 read errors in a row. Progress is saved; re-run later with -ResumeRunFolder `"$run`""}
 $done=$i+1;$el=$clock.Elapsed.TotalSeconds
 if(($done % 100) -eq 0 -or $done -eq $targets.Count){Step ("Live reads: {0:N0} of {1:N0}, elapsed {2}, ETA ~{3}" -f $done,$targets.Count,(Format-Span $el),(Format-Span ($el/$done*($targets.Count-$done))))}
 if(($done % 10) -eq 0 -or $done -eq $targets.Count){Write-Progress -Activity 'Live read of matched Okta users (read-only)' -Status ("{0:N0}/{1:N0} | elapsed {2} | ETA ~{3}" -f $done,$targets.Count,(Format-Span $el),(Format-Span ($el/$done*($targets.Count-$done)))) -PercentComplete (100*$done/$targets.Count)}
}
Write-Progress -Activity 'Live read of matched Okta users (read-only)' -Completed
$phaseTimes.LiveReads=Format-Span $clock.Elapsed.TotalSeconds

# ================= Phase 4: classify (offline; never executes) =================
Step 'Classifying the termination rows'
$queueDefs=[ordered]@{
 'ad-enabled'=@('AD / HR owners','AD account is enabled. Confirm the termination is current, check for reactivation or a stale source record. Do not mark disabled from the report alone.')
 'ad-ambiguous'=@('AD owners','More than one AD account matched. Compare every candidate (DN, GUID, domain, employeeID, state, history) using independent identifiers. Never pick the first; adjudicate manually if unresolved.')
 'ad-evidence-incomplete'=@('AD verification operator','AD evidence missing, failed, unattested, unclear or disagreeing. Re-run the AD lookup for these IDs only; do not infer a state.')
 'okta-missing'=@('Okta / HR owners','No Okta user carries this employeeNumber (or it vanished on live read). NO_OKTA_ACCOUNT rows have nothing in Okta to act on; confirm only if Okta users without an employeeNumber may include this person. Do not match by name or email.')
 'possible-rehire'=@('HR / AD owners','A live Okta account was signed into during the last 30 days although the termination is older than that: someone is using it. Confirm with HR whether the person was rehired or converted before anything is deactivated.')
 'okta-identity-drift'=@('Okta owners','Live read disagreed with the index (different ID, changed or missing employeeNumber). Investigate before any clearance.')
 'status-unsupported'=@('Pilot approver','Okta status is outside -AllowedStatuses. Decide policy for this status separately; not cleared by this run.')
 'read-errors'=@('Script operator','Okta read failed, was not completed, or is from an earlier business date. Re-run with -ResumeRunFolder; these users are read again.')
 'termination-date'=@('HR / report owner','Termination date is blank or not in the agreed -TerminationDateFormat. Correct it in the authoritative source; the row cannot be evaluated without a date.')
 'source-issues'=@('HR / report owner','Blank or repeated employee ID, dates that disagree between repeated rows, or a placeholder employee ID (on more than 5 AD accounts or Okta users, e.g. 44444). Correct the source; a placeholder ID is never a person.')
}
$adQueue=@{ENABLED='ad-enabled';MULTIPLE_AD_ONE_ENABLED='ad-enabled';MULTIPLE_AD_ACCOUNTS='ad-ambiguous';MULTIPLE_AD_DIFFERENT_NAMES='ad-ambiguous';PLACEHOLDER_ID_SUSPECTED='source-issues'}
$samePerson=@('SAME_NAME_IN_SEVERAL_DOMAINS','SAME_PERSON_ADMIN_OR_SECONDARY','EMPLOYEE_NUMBER_ACCOUNT_PLUS_ONE','SAME_PERSON_SIMILAR_NAMES','ONLY_ONE_ACCOUNT_NOW')
$adOk=@{DISABLED='AD_DISABLED';MULTIPLE_AD_ALL_DISABLED='ALL_AD_ACCOUNTS_DISABLED';NO_AD_ACCOUNT_FOUND='NO_AD_ACCOUNT'}
$errQueue=@{LIVE_READ_STALE='read-errors';LIVE_READ_PENDING='read-errors';OKTA_NOT_FOUND_LIVE='okta-missing';OKTA_ID_DRIFT='okta-identity-drift';OKTA_NO_EMPLOYEE_NUMBER='okta-identity-drift';OKTA_EMPLOYEE_NUMBER_CHANGED='okta-identity-drift'}
$idStatusFor=@{LIVE_READ_STALE='LIVE_READ_STALE';LIVE_READ_PENDING='MATCH_INDEX_ONLY';OKTA_NOT_FOUND_LIVE='NOT_FOUND_LIVE';OKTA_ID_DRIFT='MISMATCH';OKTA_NO_EMPLOYEE_NUMBER='NO_EMPLOYEE_NUMBER';OKTA_EMPLOYEE_NUMBER_CHANGED='MISMATCH'}
$today=Get-BusinessToday;$todayText=$today.ToString('yyyy-MM-dd');$recentFrom=$today.AddDays(-30)
function Get-AccountView($Cand,[string]$Emp,[bool]$NeedLive){
 $v=[ordered]@{Id=$Cand.Id;Status=$Cand.Status;Err='';Live=$null;LastLogin=$Cand.LastLogin;Provider=$Cand.ProviderType}
 if($live.ContainsKey($Cand.Id)){
  $L=$live[$Cand.Id]
  if((ConvertTo-BusinessDay $L.ReadUtc) -lt $today){$v.Err='LIVE_READ_STALE'}
  elseif($L.ReadError){$v.Err=[string]$L.ReadError}
  elseif($L.LiveStatus -eq 'NOT_FOUND'){$v.Err='OKTA_NOT_FOUND_LIVE'}
  else{
   $v.Live=$L;$v.Status=$L.LiveStatus;$v.LastLogin=$L.LastLogin;$v.Provider=($L.ProviderType+':'+$L.ProviderName)
   if($L.LiveId -cne $Cand.Id){$v.Err='OKTA_ID_DRIFT'}
   elseif($L.LiveStatus -ne 'DEPROVISIONED'){
    if(-not $L.LiveEmployeeNumber){$v.Err='OKTA_NO_EMPLOYEE_NUMBER'}elseif($L.LiveEmployeeNumber -cne $Emp){$v.Err='OKTA_EMPLOYEE_NUMBER_CHANGED'}
   }
  }
 }elseif($NeedLive){$v.Err='LIVE_READ_PENDING'}
 return [pscustomobject]$v
}
$all=New-Object 'System.Collections.Generic.List[object]';$rowViews=@{}
for($i=0;$i -lt $term.Count;$i++){
 $src=$term[$i];$e=Get-Text $src $EmployeeIdColumn
 $o=[ordered]@{SourceRowKey=('R{0:D6}' -f ($i+1));EmployeeId=$e;OktaUserId='';OktaMatchCount='';IdentityStatus='';ADState='';ADMatchCount='';ADObjectId='';ADDomain='';ADVerifiedUtc='';
  OktaStatus='';StatusSource='';ClearancePath='HOLD';WouldClear='NO';HoldReasons='';Notes='';ExecutionEligible='NO';OktaLiveIds='';OktaProvider='';TerminationDay='';TerminationDateCheck='';DateCheckedOn=$todayText;LastLoginDay='';SignInDaysAfterTermination='';AdminRoles='';LiveReadUtc='';AppLinkCount='';OktaGroupCount='';OktaGroupIds='';Queues=''}
 $hold=New-Object 'System.Collections.Generic.List[string]';$notes=New-Object 'System.Collections.Generic.List[string]';$q=New-Object 'System.Collections.Generic.List[string]'
 $dc=Get-DateCheck (Get-Text $src $TerminationDateColumn) $today;$termDay=$dc.Day;$o.TerminationDateCheck=$dc.Check
 if($null -ne $termDay){$o.TerminationDay=$termDay.ToString('yyyy-MM-dd')}
 if($dc.Check -eq 'MISSING'){$hold.Add('TERMINATION_DATE_MISSING');$q.Add('termination-date')}
 elseif($dc.Check -eq 'INVALID'){$hold.Add('TERMINATION_DATE_INVALID');$q.Add('termination-date')}
 $views=@();$liveViews=@();$adBasis='';$idChk='';$roles=@()
 if(-not $e){$hold.Add('SOURCE_ID_BLANK');$q.Add('source-issues')}
 else{
  $idChk=Get-IdDateCheck $e $today
  if($srcCount[$e] -gt 1){
   $rep=$(if($null -ne $srcSig[$e]){'SOURCE_ID_REPEATED_IDENTICAL'}else{'SOURCE_ID_REPEATED_CONFLICTING'})
   if($idChk -eq 'PASSED'){$notes.Add($rep)}elseif($dc.Check -eq 'PASSED'){$hold.Add('SOURCE_DATES_DISAGREE');$q.Add('source-issues')}
  }
  if($adMap.ContainsKey($e)){$a=$adMap[$e];$adState=$a.State;$o.ADMatchCount=$a.MatchCount;$o.ADObjectId=$a.ObjectId;$o.ADDomain=$a.Domain;$o.ADVerifiedUtc=$a.VerifiedUtc}else{$adState='NOT_IN_AD_EXPORT'}
  if($adState -eq 'MULTIPLE_AD_ACCOUNTS' -and $multi.ContainsKey($e)){
   $M=$multi[$e];$lu=[DateTime]::MinValue;$okLu=[DateTime]::TryParse((Get-Text $M 'LookupUtc'),[Globalization.CultureInfo]::InvariantCulture,[Globalization.DateTimeStyles]::AdjustToUniversal,[ref]$lu)
   $vu=[DateTime]::MinValue;$okVu=[DateTime]::TryParse([string]$o.ADVerifiedUtc,[Globalization.CultureInfo]::InvariantCulture,[Globalization.DateTimeStyles]::AdjustToUniversal,[ref]$vu)
   if($okLu -and $lu -ge [DateTime]::UtcNow.AddDays(-7) -and (-not $okVu -or $lu -ge $vu)){
    $pt=Get-Text $M 'Pattern';$stM=Get-Text $M 'State';$multiUsed++;$notes.Add('AD_MULTI_LOOKUP')
    $adState=$(
     if((Get-Text $M 'LookupComplete') -ne 'YES'){'AD_MULTI_LOOKUP_INCOMPLETE'}
     elseif($pt -eq 'PLACEHOLDER_ID_SUSPECTED'){'PLACEHOLDER_ID_SUSPECTED'}
     elseif($samePerson -contains $pt){if($stM -eq 'ALL_DISABLED'){'MULTIPLE_AD_ALL_DISABLED'}elseif($stM -eq 'SOME_ENABLED' -or $stM -eq 'ALL_ENABLED'){'MULTIPLE_AD_ONE_ENABLED'}else{'AD_MULTI_LOOKUP_NOT_FOUND'}}
     elseif($pt -eq 'DIFFERENT_NAMES'){'MULTIPLE_AD_DIFFERENT_NAMES'}
     else{'AD_MULTI_LOOKUP_NOT_FOUND'})
   }
  }
  $o.ADState=$adState
  if($adOk.ContainsKey($adState)){$adBasis=$adOk[$adState]}
  else{
   $hold.Add($(if($adState -like 'AD_*'){$adState}elseif($adState -eq 'MULTIPLE_AD_ONE_ENABLED'){'AD_ENABLED'}elseif($adState -eq 'PLACEHOLDER_ID_SUSPECTED'){'EMPLOYEE_ID_PLACEHOLDER_SUSPECTED'}else{'AD_'+$adState}))
   if($adQueue.ContainsKey($adState)){$q.Add($adQueue[$adState])}else{$q.Add('ad-evidence-incomplete')}
  }
  $cands=@();if($byEmp.ContainsKey($e)){$cands=$byEmp[$e].ToArray()}
  $o.OktaMatchCount=$cands.Count
  if($cands.Count -eq 0){$o.IdentityStatus='NOT_FOUND';$o.ClearancePath='NO_OKTA_ACCOUNT';$hold.Add('OKTA_NOT_FOUND');$q.Add('okta-missing')}
  elseif($cands.Count -gt 5){$o.IdentityStatus='PLACEHOLDER_ID_SUSPECTED';if(-not $hold.Contains('EMPLOYEE_ID_PLACEHOLDER_SUSPECTED')){$hold.Add('EMPLOYEE_ID_PLACEHOLDER_SUSPECTED')};$q.Add('source-issues')}
  else{
   $views=@($cands|ForEach-Object{Get-AccountView $_ $e ($idChk -eq 'PASSED')})
   $errs=@($views|Where-Object{$_.Err})
   foreach($v in $errs){if(-not $hold.Contains($v.Err)){$hold.Add($v.Err)};$qq=$(if($errQueue.ContainsKey($v.Err)){$errQueue[$v.Err]}else{'read-errors'});$q.Add($qq)}
   $liveViews=@($views|Where-Object{-not $_.Err -and $_.Status -ne 'DEPROVISIONED'})
   $o.OktaUserId=(@($views|ForEach-Object{$_.Id}) -join ';');$o.OktaProvider=(@($views|ForEach-Object{$_.Provider}) -join ';')
   $o.StatusSource=$(if(@($views|Where-Object{$null -eq $_.Live}).Count -eq 0){'LIVE'}else{'INDEX'})
   $o.OktaStatus=(@($views|ForEach-Object{$_.Status}) -join ';')
   $reads=@($views|Where-Object{$null -ne $_.Live}|ForEach-Object{$_.Live.ReadUtc}|Sort-Object);if($reads.Count -gt 0){$o.LiveReadUtc=$reads[0]}
   $nonDeprov=@($views|Where-Object{$_.Status -ne 'DEPROVISIONED'})
   if($cands.Count -gt 1){
    $o.OktaLiveIds=(@($nonDeprov|ForEach-Object{$_.Id}) -join ';')
    $o.IdentityStatus=$(if($nonDeprov.Count -eq 0){'DUPLICATE_ALL_DEPROVISIONED'}elseif($nonDeprov.Count -eq 1){'DUPLICATE_ONE_LIVE'}else{'DUPLICATE_MULTIPLE_LIVE'})
   }else{
    $o.IdentityStatus=$(if($errs.Count -gt 0){$k=$errs[0].Err;if($idStatusFor.ContainsKey($k)){$idStatusFor[$k]}else{$k}}elseif($null -eq $views[0].Live){'MATCH_INDEX_ONLY'}else{'MATCH'})
   }
   if($errs.Count -eq 0 -and $nonDeprov.Count -eq 0){$o.ClearancePath='ALREADY_ADDRESSED';$notes.Add($(if($cands.Count -gt 1){'ALL_MATCHES_DEPROVISIONED'}else{'ALREADY_DEPROVISIONED'}))}
   foreach($v in $liveViews){if($okStatuses -notcontains $v.Status.ToUpperInvariant()){$r0='STATUS_NOT_ALLOWED_'+$v.Status;if(-not $hold.Contains($r0)){$hold.Add($r0)};$q.Add('status-unsupported')}}
   # possible rehire: only meaningful once the date has passed
   if($dc.Check -eq 'PASSED' -and $null -ne $termDay){
    foreach($v in $liveViews){
     if($null -eq $v.Live){continue}
     $cd=ConvertTo-UtcDay $v.Live.Created;$ad=ConvertTo-UtcDay $v.Live.Activated;$ld0=ConvertTo-UtcDay $v.Live.LastLogin
     if($null -ne $cd -and $cd -gt $termDay -and -not $notes.Contains('CREATED_AFTER_TERMINATION')){$notes.Add('CREATED_AFTER_TERMINATION')}
     if($null -ne $ad -and $ad -gt $termDay -and -not $notes.Contains('ACTIVATED_AFTER_TERMINATION')){$notes.Add('ACTIVATED_AFTER_TERMINATION')}
     if($null -ne $ld0 -and $ld0 -ge $recentFrom -and $termDay -lt $recentFrom -and -not $hold.Contains('POSSIBLE_REHIRE_RECENT_SIGN_IN')){$hold.Add('POSSIBLE_REHIRE_RECENT_SIGN_IN');$q.Add('possible-rehire')}
    }
   }
   # sign-in evidence (latest across the user's not-deprovisioned accounts)
   $signViews=@($nonDeprov|Where-Object{-not $_.Err});if($cands.Count -eq 1 -and $o.ClearancePath -ne 'ALREADY_ADDRESSED'){$signViews=@($views)}
   if($signViews.Count -gt 0){
    $days=@($signViews|ForEach-Object{ConvertTo-UtcDay $_.LastLogin}|Where-Object{$null -ne $_}|Sort-Object -Descending)
    if($days.Count -eq 0){$notes.Add('NO_TIMESTAMP')}
    else{$ld=$days[0];$o.LastLoginDay=$ld.ToString('yyyy-MM-dd');if($null -ne $termDay -and $termDay -le $today -and $ld -gt $termDay){$notes.Add('SIGNED_IN_AFTER_TERMINATION');$gd=($ld-$termDay).Days;$o.SignInDaysAfterTermination=[string]$gd}}
   }
   $roles=@($liveViews|Where-Object{$null -ne $_.Live}|ForEach-Object{[string]$(Get-Prop $_.Live 'AdminRoles')})
   $o.AdminRoles=(@($roles|Where-Object{$_}|Sort-Object -Unique) -join ';')
   if($cands.Count -eq 1 -and $null -ne $views[0].Live){$o.AppLinkCount=$views[0].Live.AppLinkCount;$o.OktaGroupCount=$views[0].Live.OktaGroupCount;$o.OktaGroupIds=$views[0].Live.OktaGroupIds}
  }
 }
 if($dc.Check -eq 'PASSED' -and $idChk -eq 'PASSED' -and $o.ClearancePath -eq 'HOLD' -and $hold.Count -eq 0 -and $adBasis -and $liveViews.Count -gt 0 -and $o.StatusSource -eq 'LIVE'){
  $o.ClearancePath='HR_TERMINATED';$o.WouldClear='YES'
  $front=New-Object 'System.Collections.Generic.List[string]';$front.Add($adBasis)
  if($o.IdentityStatus -like 'DUPLICATE_*'){$front.Add($o.IdentityStatus)}
  foreach($n0 in $notes){$front.Add($n0)};$notes=$front
  if(@($liveViews|Where-Object{$_.Status -eq 'SUSPENDED'}).Count -gt 0){$notes.Add('SUSPENDED_REVIEW')}
  if($null -ne $admin){if(@($liveViews|Where-Object{$admin.ContainsKey($_.Id)}).Count -gt 0){$notes.Add('ADMIN')}}
  $realRoles=@($roles|Where-Object{$_ -and $_ -ne 'NONE' -and $_ -notlike 'CHECK_FAILED_*'})
  if($realRoles.Count -gt 0){$notes.Add('ADMIN_ROLE')}
  elseif($null -eq $admin -and @($roles|Where-Object{$_ -ne 'NONE'}).Count -gt 0){$notes.Add('ADMIN_NOT_CHECKED')}
  $rowViews[$o.SourceRowKey]=$liveViews
 }
 if($dc.Check -eq 'NOT_YET_PASSED'){$o.ClearancePath='EXCLUDED_FUTURE_TERMINATION';$o.WouldClear='NO';$hold.Clear();$hold.Add('TERMINATION_NOT_YET_PASSED');$q.Clear()}
 $o.HoldReasons=($hold -join ';');$o.Notes=($notes -join ';');$o.Queues=(@($q|Select-Object -Unique) -join ';')
 $all.Add([pscustomobject]$o)
}

# ================= Outputs =================
Step 'Writing the output files'
$all|Export-Csv -LiteralPath (Join-Path $run 'all-rows.csv') -NoTypeInformation -Encoding UTF8
$clearedRows=@($all|Where-Object{$_.WouldClear -eq 'YES'})
$acct=New-Map;$acctOrder=New-Object 'System.Collections.Generic.List[string]'
foreach($row in $clearedRows){
 foreach($v in @($rowViews[$row.SourceRowKey])){
  if($acct.ContainsKey($v.Id)){$acct[$v.Id].SourceRowKeys+=';'+$row.SourceRowKey;continue}
  $L=$v.Live;$ld=ConvertTo-UtcDay $L.LastLogin;$cd=ConvertTo-UtcDay $L.Created;$avd=ConvertTo-UtcDay $L.Activated;$td=$null;if($row.TerminationDay){$td=[datetime]::ParseExact($row.TerminationDay,'yyyy-MM-dd',[Globalization.CultureInfo]::InvariantCulture)}
  $gap='';if($null -ne $ld -and $null -ne $td -and $ld -gt $td){$gd=($ld-$td).Days;$gap=[string]$gd}
  $acct[$v.Id]=[pscustomobject][ordered]@{OktaUserId=$v.Id;EmployeeId=$row.EmployeeId;SourceRowKeys=$row.SourceRowKey;IdentityStatus=$row.IdentityStatus;OktaStatus=$v.Status;OktaProvider=$v.Provider;
   ADState=$row.ADState;ADObjectId=$row.ADObjectId;ADDomain=$row.ADDomain;ADVerifiedUtc=$row.ADVerifiedUtc;LiveReadUtc=$L.ReadUtc;
   CreatedDay=$(if($null -ne $cd){$cd.ToString('yyyy-MM-dd')}else{''});ActivatedDay=$(if($null -ne $avd){$avd.ToString('yyyy-MM-dd')}else{''});
   LastLoginDay=$(if($null -ne $ld){$ld.ToString('yyyy-MM-dd')}else{''});SignInDaysAfterTermination=$gap;AdminRoles=[string]$(Get-Prop $L 'AdminRoles');
   TerminationDay=$row.TerminationDay;TerminationDateCheck=$row.TerminationDateCheck;DateCheckedOn=$row.DateCheckedOn;AppLinkCount=$L.AppLinkCount;OktaGroupCount=$L.OktaGroupCount;OktaGroupIds=$L.OktaGroupIds;
   ClearancePath=$row.ClearancePath;WouldClear='YES';Notes=$row.Notes;ExecutionEligible='NO'}
  $acctOrder.Add($v.Id)
 }
}
$manifest=@($acctOrder|ForEach-Object{$acct[$_]})
if($manifest.Count -gt 0){$manifest|Export-Csv -LiteralPath (Join-Path $run 'clearance-manifest.csv') -NoTypeInformation -Encoding UTF8}
else{'"OktaUserId","EmployeeId","SourceRowKeys","WouldClear","ExecutionEligible"'|Set-Content -LiteralPath (Join-Path $run 'clearance-manifest.csv') -Encoding UTF8}
$adTeam=@($all|ForEach-Object{
 $why=$(if(($_.ADState -eq 'ENABLED' -or $_.ADState -eq 'MULTIPLE_AD_ONE_ENABLED') -and $_.ClearancePath -ne 'EXCLUDED_FUTURE_TERMINATION'){'AD_STILL_ENABLED_FOR_HR_LEAVER'}elseif($_.WouldClear -eq 'YES' -and (@($_.Notes -split ';') -contains 'NO_AD_ACCOUNT')){'NO_AD_ACCOUNT_FOR_HR_LEAVER'}else{''})
 if($why){[pscustomobject][ordered]@{SourceRowKey=$_.SourceRowKey;EmployeeId=$_.EmployeeId;Reason=$why;ADState=$_.ADState;ADObjectId=$_.ADObjectId;ADDomain=$_.ADDomain;TerminationDay=$_.TerminationDay;OktaUserId=$_.OktaUserId;ClearancePath=$_.ClearancePath}}
})
if($adTeam.Count -gt 0){$adTeam|Export-Csv -LiteralPath (Join-Path $run 'ad-team-followup.csv') -NoTypeInformation -Encoding UTF8}
@($all|Where-Object{$_.ClearancePath -eq 'ALREADY_ADDRESSED'})|Export-Csv -LiteralPath (Join-Path $run 'already-deprovisioned.csv') -NoTypeInformation -Encoding UTF8
@($all|Where-Object{$_.ClearancePath -eq 'EXCLUDED_FUTURE_TERMINATION'})|Export-Csv -LiteralPath (Join-Path $run 'excluded-future-termination.csv') -NoTypeInformation -Encoding UTF8
Get-ChildItem -LiteralPath (Join-Path $run 'exceptions') -Filter '*.csv'|Remove-Item -Force
$queueCounts=[ordered]@{}
foreach($name in $queueDefs.Keys){
 $rows=@($all|Where-Object{(@($_.Queues -split ';')) -contains $name})
 $queueCounts[$name]=$rows.Count
 if($rows.Count -gt 0){$rows|Select-Object *,@{n='Owner';e={$queueDefs[$name][0]}},@{n='NextStep';e={$queueDefs[$name][1]}},@{n='Resolution';e={''}},@{n='ResolvedBy';e={''}},@{n='ResolvedOn';e={''}},@{n='EvidenceRef';e={''}}|Export-Csv -LiteralPath (Join-Path (Join-Path $run 'exceptions') ($name+'.csv')) -NoTypeInformation -Encoding UTF8}
}
function Get-Counts($Values){$h=[ordered]@{};foreach($g in @($Values|Where-Object{$_}|Group-Object|Sort-Object Count -Descending)){$h[$g.Name]=$g.Count};return $h}
$holdCounts=Get-Counts @($all|ForEach-Object{if($_.HoldReasons){$_.HoldReasons -split ';'}})
$noteCounts=Get-Counts @($clearedRows|ForEach-Object{if($_.Notes){$_.Notes -split ';'}})
$adTeamCounts=Get-Counts @($adTeam|ForEach-Object{$_.Reason})
$adCounts=Get-Counts @($all|ForEach-Object{$_.ADState})
$idCounts=Get-Counts @($all|ForEach-Object{$_.IdentityStatus})
$pathCounts=Get-Counts @($all|ForEach-Object{$_.ClearancePath})
$dateCounts=Get-Counts @($all|ForEach-Object{$_.TerminationDateCheck})
$overlap=Get-Counts @($all|ForEach-Object{$qs=@($_.Queues -split ';'|Where-Object{$_}|Sort-Object);for($a=0;$a -lt $qs.Count;$a++){for($b=$a+1;$b -lt $qs.Count;$b++){$qs[$a]+' + '+$qs[$b]}}})
$gapCounts=[ordered]@{'1-3 days'=0;'4-30 days'=0;'31+ days'=0}
foreach($m3 in $manifest){if($m3.SignInDaysAfterTermination){$dd=[int]$m3.SignInDaysAfterTermination;if($dd -le 3){$gapCounts['1-3 days']++}elseif($dd -le 30){$gapCounts['4-30 days']++}else{$gapCounts['31+ days']++}}}
$adminCounts=Get-Counts @($manifest|ForEach-Object{if(-not $_.AdminRoles){'NOT_READ'}elseif($_.AdminRoles -eq 'NONE'){'NONE'}elseif($_.AdminRoles -like 'CHECK_FAILED_*'){$_.AdminRoles}else{'HAS_ADMIN_ROLE'}})
$noEmpStatusCounts=Get-Counts @($noEmpStatus.ToArray());$noEmpSourceCounts=Get-Counts @($noEmpSource.ToArray())
$provCounts=Get-Counts @($all|Where-Object{$_.ClearancePath -eq 'HOLD' -and $_.OktaProvider}|ForEach-Object{($_.OktaProvider -split ';')})
$repeatedRows=0;foreach($k in $srcCount.Keys){if($srcCount[$k] -gt 1){$repeatedRows+=$srcCount[$k]}}
$summary=[ordered]@{
 Version=$Version;GeneratedUtc=[DateTime]::UtcNow.ToString('o');RunFolder=$run;InputSha256=$hashes;OrgPinned=$true
 Source=[ordered]@{Rows=$term.Count;UniqueEmployeeIds=$srcCount.Count;BlankRows=$srcBlank;RowsWithRepeatedId=$repeatedRows;TerminationDateColumn=$TerminationDateColumn}
 AdMultiLookup=[ordered]@{File=$(if($AdMultiAccountCsv){Split-Path -Leaf $AdMultiAccountCsv}else{''});EmployeeIds=$multi.Count;RowsUsingIt=$multiUsed}
 TerminationDates=[ordered]@{BusinessTimeZone=$tz.Id;Formats=($dateFormats -join ';');DateCheckedOn=$todayText;Rule='evaluated only when the termination date is before DateCheckedOn; no override';Checks=$dateCounts}
 AdEvidence=[ordered]@{Rows=$adMap.Count;SourceIdsMissingFromAdFile=$srcNotInAd;AdRowsNotInSource=$adNotInSource;LookupIncomplete=@($adMap.Values|Where-Object{$_.State -eq 'AD_LOOKUP_INCOMPLETE'}).Count;ObservedEmployeeIdColumn=$hasAdObserved;StatesPerSourceRow=$adCounts}
 OktaIndex=[ordered]@{Users=$byId.Count;Deprovisioned=$deprovCount;WithoutEmployeeNumber=$noEmp;EmployeeNumbersSharedByMoreThanOneUser=$sharedEmp;InvalidIdsExcluded=$badIds;StartedUtc=$ix.StartedUtc;FinishedUtc=$ix.FinishedUtc}
 IdentityStatus=$idCounts;ClearancePath=$pathCounts;WouldClear=$clearedRows.Count;ManifestOktaAccounts=$manifest.Count;AdTeamFollowUp=$adTeamCounts;ExecutionEligible=0
 HoldReasons=$holdCounts;NotesOnClearedRows=$noteCounts;ExceptionQueues=$queueCounts;QueueOverlaps=$overlap;SignInAfterTerminationOnCleared=$gapCounts;AdminRolesOnCleared=$adminCounts;OktaUsersWithoutEmployeeNumberByStatus=$noEmpStatusCounts;OktaUsersWithoutEmployeeNumberBySource=$noEmpSourceCounts;HeldRowsByOktaProvider=$provCounts
 Rules=[ordered]@{AllowedStatuses=($okStatuses -join ',');EmployeeIdNormalisation='trim whitespace; exact, case-sensitive; leading zeros significant';AdminCheck=$(if($null -eq $admin){'NOT_SUPPLIED (ADMIN_NOT_CHECKED on cleared rows)'}else{'notes from supplied admin list'});CaptureAccess=[bool]$CaptureAccess}
 Requests=$script:requests;PhaseTimes=$phaseTimes
}
Save-Json $summary (Join-Path $run 'summary.json')

$lines=New-Object 'System.Collections.Generic.List[string]'
$lines.Add("Okta leaver reconciliation v$Version - AGGREGATE ONLY (no identifiers)")
$lines.Add('Generated UTC: '+$summary.GeneratedUtc)
$lines.Add(("Termination dates checked against {0} ({1}); only dates before it are evaluated" -f $todayText,$tz.Id))
$lines.Add(("Source rows {0} | unique employee IDs {1} | blank {2} | rows with a repeated ID {3}" -f $term.Count,$srcCount.Count,$srcBlank,$repeatedRows))
$lines.Add(("AD evidence rows {0} | source IDs missing from AD file {1} | AD rows not in source {2}" -f $adMap.Count,$srcNotInAd,$adNotInSource))
$lines.Add(("Multi-AD lookup: {0} | employee IDs in it {1} | rows that used it {2}" -f $(if($AdMultiAccountCsv){'supplied'}else{'not supplied'}),$multi.Count,$multiUsed))
$lines.Add(("Okta index users {0} | deprovisioned {1} | no employeeNumber {2} | employeeNumbers shared by >1 user {3}" -f $byId.Count,$deprovCount,$noEmp,$sharedEmp))
foreach($pair in @(@('Termination date check',$dateCounts),@('AD state (per source row)',$adCounts),@('Identity',$idCounts),@('Clearance path',$pathCounts),@('Hold reasons',$holdCounts),@('Notes on cleared rows',$noteCounts),@('Exception queues',$queueCounts),@('Rows in two queues at once',$overlap),@('Held rows by Okta account source',$provCounts),@('AD team follow-up',$adTeamCounts),@('Cleared Okta accounts: sign-in after termination',$gapCounts),@('Cleared Okta accounts: admin roles',$adminCounts),@('Okta users without employeeNumber, by status',$noEmpStatusCounts),@('Okta users without employeeNumber, by source',$noEmpSourceCounts))){
 $lines.Add($pair[0]+':');foreach($k in $pair[1].Keys){$lines.Add(('  {0} {1}' -f $k,$pair[1][$k]))}
}
$final=@($all|Where-Object{$_.ClearancePath -ne 'HOLD'}).Count
$lines.Add(("Final state reached: {0} of {1} rows (cleared {2}, already addressed {3}, no Okta account {4}, excluded not yet terminated {5}); still held {6}" -f $final,$all.Count,$clearedRows.Count,@($all|Where-Object{$_.ClearancePath -eq 'ALREADY_ADDRESSED'}).Count,@($all|Where-Object{$_.ClearancePath -eq 'NO_OKTA_ACCOUNT'}).Count,@($all|Where-Object{$_.ClearancePath -eq 'EXCLUDED_FUTURE_TERMINATION'}).Count,($all.Count-$final)))
$lines.Add(("  residual risk for 'no Okta account': {0} Okta users have no employeeNumber" -f $noEmp))
$lines.Add(("WouldClear=YES rows {0} | Okta accounts in the clearance manifest {1} | ExecutionEligible=YES 0" -f $clearedRows.Count,$manifest.Count))
$lines|Set-Content -LiteralPath (Join-Path $run 'aggregate-summary.txt') -Encoding UTF8
$lines|ForEach-Object{Write-Host $_}
Write-Host "Read-only reconciliation complete: $run. Nothing was changed in Okta."
}finally{$runLock.Dispose()}
````
