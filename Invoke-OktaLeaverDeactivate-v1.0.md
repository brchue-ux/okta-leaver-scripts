# Invoke-OktaLeaverDeactivate-v1.0.ps1: Deactivation engine (read-only copy for review)

This is a text copy for reading and review only. **Do not run it, and do not rebuild a script from it.**
Run only the real `Invoke-OktaLeaverDeactivate-v1.0.ps1`, installed with the update command. Its fingerprint must be:

`BF38F5EA2FD402333A1C92F657F9DEB1F235627649EEFE7B34048F43FF179888`

````powershell
# Invoke-OktaLeaverDeactivate v1.0 | Windows PowerShell 5.1
# CHANGES OKTA ACCOUNTS, but only with -Execute AND a typed confirmation. Without -Execute it is a read-only plan.
#
# PURPOSE
#  Suspend, deactivate or un-suspend Okta accounts of terminated employees, one account at a time, re-proving every
#  account's eligibility from fresh evidence immediately before changing it. The reconciliation's clearance manifest is
#  only the CANDIDATE LIST: WouldClear=YES is never treated as permission or as evidence.
#
# ACTIONS
#  -Action Suspend     ACTIVE accounts only (Okta cannot suspend any other status). Sign-in is blocked, app
#                      assignments are kept, and it is fully reversible with -Action Unsuspend. Open sessions are
#                      ended too unless -KeepSessions.
#  -Action Deactivate  Okta DEPROVISIONED. Direct app assignments are removed and are NOT restored by reactivation;
#                      apps with provisioning may disable or delete the person's account downstream. Group memberships
#                      are kept. An ACTIVE account must have been suspended by this tool at least -SoakDays days ago
#                      (default 3; 0 turns the soak off). Accounts in other statuses (PASSWORD_EXPIRED, LOCKED_OUT,
#                      PROVISIONED, STAGED, RECOVERY) cannot be suspended, so they are deactivated directly.
#  -Action Unsuspend   reverses this tool's own suspensions (from the ledger). No other account is ever touched.
#
# EVERY ACCOUNT IS RE-PROVEN TWICE (plan, then again seconds before the change). An account is changed only when ALL hold:
#  - it is in a FINISHED reconciliation run (v1.7) no older than -MaxManifestAgeDays, with WouldClear=YES;
#  - the full 20-character Okta ID reads back live with the same ID and the same employeeNumber;
#  - every row for the employee ID in the CURRENT termination report (-TerminationCsv; pass the newest HR file) has a
#    valid termination date strictly before today in -BusinessTimeZone. Missing from the report = held (rescinded?);
#  - a live AD lookup on every server in -AdServers succeeds and finds no ENABLED account with that employeeID
#    (no AD account = allowed with note NO_AD_ACCOUNT, per policy); the number of AD accounts has not changed since the
#    reconciliation; more than 5 = placeholder ID, held;
#  - a live Okta search for the employeeNumber finds no live account that is not in the manifest (a new account for
#    the same ID suggests a rehire) and at most 5 accounts (placeholder guard);
#  - no sign-in within -RecentSignInDays when the termination is older than that (possible rehire);
#  - the account is not the token's own account, not on -ExclusionCsv (legal hold etc.), does not own an active Okta
#    API token (integrations would break; checked from GET /api/v1/api-tokens or -ApiTokenOwnersCsv), and has no
#    service/shared-account marker in its login, names or userType;
#  - Okta shows no status transition in progress, and the account was not re-enabled by someone else after this
#    tool or the reconciliation acted (we never fight a deliberate reversal).
#  Admin roles never block; they are recorded (ADMIN_ROLE / ADMIN_NOT_CHECKED).
#
# SAFETY OF THE CHANGE ITSELF
#  - Before each change: a snapshot (user, groups, every app assignment with its scope) is saved and hashed, and an
#    INTENT line is written to the ledger (OutputRoot\deactivation-ledger.csv) BEFORE the request is sent.
#  - After each change the account is read again until the new status is confirmed (VERIFIED) or not.
#  - Ambiguous results (timeout, network error, HTTP 5xx) are never blindly repeated: the account is read first; if
#    the change already happened it is recorded, otherwise it is retried at most twice. HTTP 429 waits for the reset.
#  - HTTP 401 or 403 on a change stops the whole run (token revoked or lacking permission).
#  - -StopAfterConsecutiveFailures (default 3) failed or unconfirmed changes in a row stop the run.
#  - On start, any ledger INTENT without an outcome (power cut, Ctrl+C) is resolved by reading the account first.
#  - An account already changed by this tool is never changed again; already-suspended / deprovisioned accounts skip.
#  - Create a file named STOP in the output root or the run folder to stop cleanly before the next account.
#  - Only these Okta writes exist: POST .../lifecycle/suspend, .../unsuspend, .../deactivate?sendEmail=false and
#    DELETE /api/v1/users/{id}/sessions. Accounts are never deleted. Other endpoints are refused by the script.
#  - The PC clock must agree with Okta's within 5 minutes (the date rule depends on it).
#  - At most -MaxAccounts accounts are changed per run; one run at a time per output root (engine.lock).
#
# OUTPUT (exec-<time>-<action> folder, access restricted on Windows): plan.csv, results.csv, restore-plan.csv,
#  snapshots\, aggregate-summary.txt (counts only, safe to share), run.json. The ledger is shared by all runs.
[CmdletBinding()]
param(
 [Parameter(Mandatory=$true)][ValidateSet('Suspend','Deactivate','Unsuspend')][string]$Action,
 [Parameter(Mandatory=$true)][string]$OktaUrl,
 [Parameter(Mandatory=$true)][string]$ExpectedOrgId,
 [Parameter(Mandatory=$true)][string]$BusinessTimeZone,
 [Parameter(Mandatory=$true)][ValidateRange(1,5000)][int]$MaxAccounts,
 [string]$ReconcileRunFolder='',
 [string]$TerminationCsv='',
 [string]$TerminationDateFormat='',
 [string]$EmployeeIdColumn='EmployeeId',
 [string]$TerminationDateColumn='TerminationDate',
 [string[]]$AdServers=@(),
 [string]$PilotListCsv='',
 [string]$ExclusionCsv='',
 [string]$ApiTokenOwnersCsv='',
 [switch]$SkipApiTokenCheck,
 [ValidateRange(0,90)][int]$SoakDays=3,
 [ValidateRange(1,30)][int]$MaxManifestAgeDays=7,
 [ValidateRange(1,365)][int]$RecentSignInDays=30,
 [switch]$KeepSessions,
 [switch]$Execute,
 [string]$OutputRoot='',
 [ValidateRange(10,600)][int]$MaxRequestsPerMinute=300,
 [ValidateRange(1,120)][int]$MaxWritesPerMinute=30,
 [ValidateRange(1,20)][int]$StopAfterConsecutiveFailures=3
)
$ErrorActionPreference='Stop';Set-StrictMode -Version 2
$Version='1.0'
$IdPattern='^00u[A-Za-z0-9]{17}$'
$EmpPattern='^[A-Za-z0-9._-]{1,64}$'
$ServiceRx='(?i)(^|[^a-z])(svc|service|srv|api|integration|automation|bot|batch|sync|breakglass|break-glass|emergency|shared|generic|noreply|no-reply|system|kiosk)([^a-z]|$)'
if(-not $OutputRoot){$OutputRoot=Join-Path $env:USERPROFILE 'OktaLeaverDeactivate'}
$target=@{Suspend='SUSPENDED';Deactivate='DEPROVISIONED';Unsuspend='ACTIVE'}[$Action]

function Step([string]$Msg){Write-Host ('[{0}] {1}' -f (Get-Date).ToString('HH:mm:ss'),$Msg)}
function Get-Prop($Obj,[string]$Name){
 if($null -eq $Obj){return $null}
 if($Obj -is [Collections.IDictionary]){if($Obj.Contains($Name)){return $Obj[$Name]};return $null}
 $p=$Obj.PSObject.Properties[$Name];if($null -eq $p){return $null};return $p.Value
}
function Get-Text($Obj,[string]$Name){$v=Get-Prop $Obj $Name;if($null -eq $v){return ''};return ([string]$v).Trim()}
function Get-Columns($Rows){if(@($Rows).Count -lt 1){return @()};return @($Rows[0].PSObject.Properties.Name)}
function New-Map{return [Collections.Hashtable]::new([StringComparer]::Ordinal)}
function New-List{return New-Object 'System.Collections.Generic.List[string]'}
function Read-InputCsv([string]$Path,[string]$Label){
 if(-not(Test-Path -LiteralPath $Path -PathType Leaf)){throw "STOP: $Label not found: $Path"}
 $rows=@(Import-Csv -LiteralPath $Path)
 return ,$rows
}
function Save-Json($Obj,[string]$Path){$tmp=$Path+'.tmp';($Obj|ConvertTo-Json -Depth 8)|Set-Content -LiteralPath $tmp -Encoding UTF8;Move-Item -LiteralPath $tmp -Destination $Path -Force}
function Get-BusinessToday{return [TimeZoneInfo]::ConvertTimeFromUtc([DateTime]::UtcNow,$script:tz).Date}
function ConvertTo-BusinessDay([string]$UtcText){
 if(-not $UtcText){return $null}
 try{$u=[DateTimeOffset]::Parse($UtcText,[Globalization.CultureInfo]::InvariantCulture).UtcDateTime;return [TimeZoneInfo]::ConvertTimeFromUtc($u,$script:tz).Date}catch{return $null}
}
function ConvertTo-IsoText($Value){
 if($null -eq $Value){return ''}
 if($Value -is [datetime]){return ([DateTimeOffset]$Value).UtcDateTime.ToString('yyyy-MM-ddTHH:mm:ss.fffZ')}
 return [string]$Value
}
function ConvertTo-TermDay([string]$Text){
 $t=$Text.Trim();if(-not $t){return $null}
 $d=[datetime]::MinValue
 if([datetime]::TryParseExact($t,$script:dateFormats,[Globalization.CultureInfo]::InvariantCulture,[Globalization.DateTimeStyles]::None,[ref]$d)){return $d.Date}
 return $null
}

# ================= Phase 1: offline validation (nothing contacted yet) =================
Step "Okta leaver deactivation engine v$Version | action $Action | $(if($Execute){'EXECUTE (changes accounts after you confirm)'}else{'PLAN ONLY (no changes)'})"
$tz=$null;try{$tz=[TimeZoneInfo]::FindSystemTimeZoneById($BusinessTimeZone)}catch{}
if($null -eq $tz){throw "STOP: -BusinessTimeZone '$BusinessTimeZone' is not a known time zone ID"}
$needEvidence=($Action -ne 'Unsuspend')
$manifest=New-Map;$manifestByEmp=New-Map;$recon=$null;$reconCreated=[DateTime]::MinValue
$srcDates=New-Map;$excludeIds=New-Map;$excludeEmps=New-Map;$pilot=$null;$tokenOwners=New-Map
if($needEvidence){
 if(-not $ReconcileRunFolder){throw 'STOP: -ReconcileRunFolder is required for Suspend and Deactivate'}
 if(-not $TerminationCsv){throw 'STOP: -TerminationCsv is required (pass the newest HR termination report)'}
 if(-not $TerminationDateFormat){throw 'STOP: -TerminationDateFormat is required'}
 if(@($AdServers|Where-Object{$_}).Count -lt 1){throw "STOP: -AdServers is required (one or more AD domains or domain controllers; '.' means this PC's domain). Live AD evidence is mandatory."}
 if(-not(Test-Path -LiteralPath $ReconcileRunFolder -PathType Container)){throw 'STOP: -ReconcileRunFolder not found'}
 $rj=Join-Path $ReconcileRunFolder 'run.json';$sj=Join-Path $ReconcileRunFolder 'summary.json';$mf=Join-Path $ReconcileRunFolder 'clearance-manifest.csv'
 foreach($f in @($rj,$sj,$mf)){if(-not(Test-Path -LiteralPath $f -PathType Leaf)){throw "STOP: the reconciliation run is not finished ($(Split-Path -Leaf $f) missing)"}}
 $recon=Get-Content -LiteralPath $rj -Raw|ConvertFrom-Json
 if(-not ([string]$recon.Version).StartsWith('1.7')){throw "STOP: the reconciliation run was made by version $($recon.Version); this engine needs a v1.7 run"}
 if([string]$recon.ExpectedOrgId -cne $ExpectedOrgId){throw 'STOP: the reconciliation run belongs to a different Okta org'}
 if(([string]$recon.OktaUrl).TrimEnd('/') -ne $OktaUrl.TrimEnd('/')){throw 'STOP: the reconciliation run used a different Okta URL'}
 if(-not [DateTime]::TryParse([string]$recon.CreatedUtc,[Globalization.CultureInfo]::InvariantCulture,[Globalization.DateTimeStyles]::AdjustToUniversal,[ref]$reconCreated)){throw 'STOP: reconciliation run.json has no readable CreatedUtc'}
 $age=([DateTime]::UtcNow-$reconCreated).TotalDays
 if($age -gt $MaxManifestAgeDays){throw ("STOP: the reconciliation run is {0:N1} days old (limit {1}). Run a new reconciliation first." -f $age,$MaxManifestAgeDays)}
 if($age -lt -0.01){throw 'STOP: the reconciliation run is dated in the future; check this PC clock'}
 foreach($r in (Read-InputCsv $mf 'Clearance manifest')){
  $id=Get-Text $r 'OktaUserId'
  if(-not $id){continue}
  if($id -cnotmatch $IdPattern){throw 'STOP: the clearance manifest contains an Okta ID that is not a full 20-character ID'}
  if((Get-Text $r 'WouldClear') -ne 'YES' -or (Get-Text $r 'ClearancePath') -ne 'HR_TERMINATED'){continue}
  if($manifest.ContainsKey($id)){throw 'STOP: the clearance manifest lists the same Okta account twice'}
  $manifest[$id]=$r;$e=Get-Text $r 'EmployeeId'
  if(-not $manifestByEmp.ContainsKey($e)){$manifestByEmp[$e]=New-List};$manifestByEmp[$e].Add($id)
 }
 Step ("Reconciliation run {0} ({1:N1} days old): {2} accounts cleared" -f (Split-Path -Leaf $ReconcileRunFolder),$age,$manifest.Count)
 $term=Read-InputCsv $TerminationCsv 'Termination report'
 if($term.Count -lt 1){throw 'STOP: termination report is empty'}
 $tc=Get-Columns $term
 foreach($c in @($EmployeeIdColumn,$TerminationDateColumn)){if($tc -notcontains $c){throw "STOP: termination report has no '$c' column"}}
 $dateFormats=[string[]]@($TerminationDateFormat -split ';'|ForEach-Object{$_.Trim()}|Where-Object{$_})
 foreach($r in $term){$e=Get-Text $r $EmployeeIdColumn;if(-not $e){continue};if(-not $srcDates.ContainsKey($e)){$srcDates[$e]=New-List};$srcDates[$e].Add((Get-Text $r $TerminationDateColumn))}
 if($ExclusionCsv){
  $rows=Read-InputCsv $ExclusionCsv 'Exclusion list';$xc=Get-Columns $rows
  if($xc -notcontains 'OktaUserId' -and $xc -notcontains 'EmployeeId'){throw 'STOP: the exclusion list needs an OktaUserId or EmployeeId column'}
  foreach($r in $rows){$v=Get-Text $r 'OktaUserId';if($v){$excludeIds[$v]=$true};$v=Get-Text $r 'EmployeeId';if($v){$excludeEmps[$v]=$true}}
  Step "Exclusion list: $($excludeIds.Count) Okta IDs, $($excludeEmps.Count) employee IDs"
 }
 if($ApiTokenOwnersCsv){
  $rows=Read-InputCsv $ApiTokenOwnersCsv 'API token owner list'
  if((Get-Columns $rows) -notcontains 'UserId'){throw 'STOP: the API token owner list needs a UserId column (full Okta user IDs)'}
  foreach($r in $rows){$v=Get-Text $r 'UserId';if($v -cmatch $IdPattern){$tokenOwners[$v]=$true}elseif($v){throw 'STOP: the API token owner list must contain only full 20-character Okta user IDs'}}
 }
 if(-not (Get-Command Get-ADUser -ErrorAction SilentlyContinue)){
  Step 'Loading the AD module'
  try{Import-Module ActiveDirectory -ErrorAction Stop}catch{}
  if(-not (Get-Command Get-ADUser -ErrorAction SilentlyContinue)){throw 'STOP: the ActiveDirectory module (RSAT) is not available on this PC. Live AD evidence is mandatory.'}
 }
 foreach($s in @($AdServers|Where-Object{$_})){
  $a=@{LDAPFilter='(employeeID=fm-preflight-check)';Properties=@('Enabled')};if($s -ne '.'){$a.Server=$s}
  try{$null=@(Get-ADUser @a)}catch{throw "STOP: AD server '$s' did not answer a test lookup ($($_.Exception.Message)). Check the domain name and that this PC can reach it."}
 }
 Step "AD answered a test lookup on: $(@($AdServers|Where-Object{$_}) -join ', ')"
}
if($PilotListCsv){
 $rows=Read-InputCsv $PilotListCsv 'Pilot list'
 if((Get-Columns $rows) -notcontains 'OktaUserId'){throw 'STOP: the pilot list needs an OktaUserId column'}
 $pilot=New-Object 'System.Collections.Generic.List[string]';$seen=New-Map
 foreach($r in $rows){$v=Get-Text $r 'OktaUserId';if(-not $v){continue};if($v -cnotmatch $IdPattern){throw 'STOP: the pilot list must contain only full 20-character Okta IDs'};if(-not $seen.ContainsKey($v)){$seen[$v]=$true;$pilot.Add($v)}}
 if($pilot.Count -lt 1){throw 'STOP: the pilot list is empty'}
 Step "Pilot list: $($pilot.Count) accounts"
}
if(-not $needEvidence -and -not $SkipApiTokenCheck){$SkipApiTokenCheck=$true}

# ================= Output root, lock, ledger =================
$isWin=($env:OS -eq 'Windows_NT')
if(-not(Test-Path -LiteralPath $OutputRoot)){New-Item -ItemType Directory -Path $OutputRoot -Force|Out-Null;if($isWin){& icacls.exe $OutputRoot /inheritance:r /grant:r ("$env:USERDOMAIN\$env:USERNAME"+':(OI)(CI)F')|Out-Null}}
$engineLock=$null
try{$engineLock=New-Object IO.FileStream((Join-Path $OutputRoot 'engine.lock'),[IO.FileMode]::OpenOrCreate,[IO.FileAccess]::ReadWrite,[IO.FileShare]::None,1,[IO.FileOptions]::DeleteOnClose)}catch{}
if($null -eq $engineLock){throw 'STOP: another run of this engine is using this output folder (engine.lock is held). Let it finish first.'}
try{
if(Test-Path -LiteralPath (Join-Path $OutputRoot 'STOP')){throw 'STOP: a STOP file exists in the output folder. Delete it to run again.'}
$ledgerPath=Join-Path $OutputRoot 'deactivation-ledger.csv'
$ledgerCols='Utc','ExecRun','ActionId','OktaUserId','EmployeeId','Action','Event','Http','StatusBefore','StatusAfter','Detail','SnapshotSha256'
if(-not(Test-Path -LiteralPath $ledgerPath)){[IO.File]::WriteAllText($ledgerPath,(($ledgerCols|ForEach-Object{'"'+$_+'"'}) -join ',')+"`r`n",[Text.UTF8Encoding]::new($false))}
$ledger=New-Object 'System.Collections.Generic.List[object]'
foreach($r in @(Import-Csv -LiteralPath $ledgerPath)){$ledger.Add($r)}
function Write-Ledger([string]$ActionId,[string]$Id,[string]$Emp,[string]$Act,[string]$Event,[string]$Http,[string]$Before,[string]$After,[string]$Detail,[string]$Sha){
 $vals=@([DateTime]::UtcNow.ToString('o'),$script:execName,$ActionId,$Id,$Emp,$Act,$Event,$Http,$Before,$After,$Detail,$Sha)
 $line=(($vals|ForEach-Object{'"'+([string]$_).Replace('"','""')+'"'}) -join ',')+"`r`n"
 $fs=New-Object IO.FileStream($script:ledgerPath,[IO.FileMode]::Append,[IO.FileAccess]::Write,[IO.FileShare]::Read)
 try{$b=[Text.UTF8Encoding]::new($false).GetBytes($line);$fs.Write($b,0,$b.Length);$fs.Flush($true)}finally{$fs.Dispose()}
 $o=[ordered]@{};for($i=0;$i -lt $script:ledgerCols.Count;$i++){$o[$script:ledgerCols[$i]]=[string]$vals[$i]}
 $script:ledger.Add([pscustomobject]$o)
}
$doneEvents=@('VERIFIED','VERIFIED_AFTER_AMBIGUOUS','ALREADY_DONE','RESOLVED_DONE')
$endEvents=@('VERIFIED','VERIFIED_AFTER_AMBIGUOUS','ALREADY_DONE','RESOLVED_DONE','RESOLVED_NOT_DONE','NOT_VERIFIED','FAILED','UNCERTAIN')
function Get-LastDone([string]$Id,[string[]]$Acts){
 $last=$null
 foreach($r in $script:ledger){if($r.OktaUserId -ceq $Id -and $Acts -contains $r.Action -and $script:doneEvents -contains $r.Event){$last=$r}}
 return $last
}

$execName='exec-'+[DateTime]::UtcNow.ToString('yyyyMMdd-HHmmss-fff')+'-'+$Action.ToLowerInvariant()
$exec=Join-Path $OutputRoot $execName
New-Item -ItemType Directory -Path $exec|Out-Null
New-Item -ItemType Directory -Path (Join-Path $exec 'snapshots')|Out-Null
$runInfo=[ordered]@{Version=$Version;Action=$Action;Execute=[bool]$Execute;CreatedUtc=[DateTime]::UtcNow.ToString('o');Operator="$env:USERDOMAIN\$env:USERNAME";Computer=$env:COMPUTERNAME;OktaUrl=$OktaUrl;ExpectedOrgId=$ExpectedOrgId;MaxAccounts=$MaxAccounts;SoakDays=$SoakDays;ReconcileRunFolder=$ReconcileRunFolder;TerminationCsvSha256=$(if($TerminationCsv){(Get-FileHash -LiteralPath $TerminationCsv -Algorithm SHA256).Hash}else{''});AdServers=($AdServers -join ';');PilotList=$PilotListCsv;ExclusionList=$ExclusionCsv}
Save-Json $runInfo (Join-Path $exec 'run.json')
Step "Run folder: $exec"

# ================= Org pin, token, guarded HTTP =================
$u=[uri]$OktaUrl;if($u.Scheme -ne 'https' -or $u.AbsolutePath -ne '/' -or $u.Query){throw 'STOP: -OktaUrl must be the bare https base URL'}
[Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12
Step "Checking the Okta org at $OktaUrl"
$org=$null;try{$org=Invoke-RestMethod -Method GET -Uri ($OktaUrl.TrimEnd('/')+'/.well-known/okta-organization') -TimeoutSec 45}catch{throw "STOP: could not reach the Okta org ($($_.Exception.Message))"}
if([string]$(Get-Prop $org 'id') -cne $ExpectedOrgId){throw 'STOP: org pin mismatch: this URL is not the expected Okta org'}
$base=([string]$org._links.organization.href).TrimEnd('/');$origin=([uri]$base).Authority
Write-Host 'Paste the API token for CHANGES and press Enter. Nothing shows while you type or paste.' -ForegroundColor Yellow
$secure=Read-Host 'Token' -AsSecureString
$ptr=[Runtime.InteropServices.Marshal]::SecureStringToBSTR($secure)
try{$token=[Runtime.InteropServices.Marshal]::PtrToStringBSTR($ptr)}finally{[Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr)}
if(-not $token){throw 'STOP: empty token'}
$headers=@{Authorization='SSWS '+$token;Accept='application/json'};$token=$null

$gapMs=[Math]::Ceiling(60000/$MaxRequestsPerMinute);$writeGapMs=[Math]::Ceiling(60000/$MaxWritesPerMinute)
$reqClock=[Diagnostics.Stopwatch]::StartNew();$lastReqMs=-1000000;$lastWriteMs=-1000000;$requests=0;$writes=0
function Get-Header($Resp,[string]$Name){
 $v=$null;try{$v=$Resp.Headers[$Name]}catch{return ''}
 if($null -eq $v){return ''};if($v -is [array]){return ($v -join ',')};return [string]$v
}
function Test-Endpoint([string]$Method,[string]$Url){
 $uri=[uri]$Url;$p=$uri.AbsolutePath;$q=$uri.Query;$ok=$false
 if($Method -eq 'GET'){$ok=($p -ceq '/api/v1/users/me' -or $p -ceq '/api/v1/users' -or $p -ceq '/api/v1/apps' -or $p -ceq '/api/v1/api-tokens' -or $p -cmatch '^/api/v1/users/00u[A-Za-z0-9]{17}(?:/(?:groups|roles))?$' -or $p -cmatch '^/api/v1/apps/0oa[A-Za-z0-9]{17}/users/00u[A-Za-z0-9]{17}$')}
 elseif($Method -eq 'POST'){$ok=(($p -cmatch '^/api/v1/users/00u[A-Za-z0-9]{17}/lifecycle/(?:suspend|unsuspend)$' -and -not $q) -or ($p -cmatch '^/api/v1/users/00u[A-Za-z0-9]{17}/lifecycle/deactivate$' -and $q -ceq '?sendEmail=false'))}
 elseif($Method -eq 'DELETE'){$ok=($p -cmatch '^/api/v1/users/00u[A-Za-z0-9]{17}/sessions$' -and $q -ceq '?oauthTokens=true')}
 if($uri.Scheme -ne 'https' -or $uri.Authority -ine $script:origin -or -not $ok){throw "Blocked $Method endpoint"}
}
function Wait-Turn([bool]$IsWrite){
 $w=$script:gapMs-($script:reqClock.ElapsedMilliseconds-$script:lastReqMs)
 if($IsWrite){$w2=$script:writeGapMs-($script:reqClock.ElapsedMilliseconds-$script:lastWriteMs);if($w2 -gt $w){$w=$w2}}
 if($w -gt 0){Start-Sleep -Milliseconds $w}
 $script:lastReqMs=$script:reqClock.ElapsedMilliseconds;$script:requests++
 if($IsWrite){$script:lastWriteMs=$script:lastReqMs;$script:writes++}
}
function Watch-RateLimit($Response){
 $rem=0L;$lim=0L;$rst=0L
 if([long]::TryParse((Get-Header $Response 'X-Rate-Limit-Remaining'),[ref]$rem) -and [long]::TryParse((Get-Header $Response 'X-Rate-Limit-Limit'),[ref]$lim) -and [long]::TryParse((Get-Header $Response 'X-Rate-Limit-Reset'),[ref]$rst) -and $lim -gt 0 -and $rem -le [Math]::Max(2,[Math]::Floor($lim/10))){
  $s=[Math]::Max(1,[Math]::Min(120,$rst-[DateTimeOffset]::UtcNow.ToUnixTimeSeconds()+1));Step "Okta rate limit nearly used ($rem of $lim left); pausing ${s}s";Start-Sleep -Seconds $s
 }
}
function Get-ErrorStatus($Err){
 $resp=$null;if($null -ne $Err.Exception.PSObject.Properties['Response']){$resp=$Err.Exception.Response}
 $st=0;if($null -ne $resp){try{$st=[int]$resp.StatusCode}catch{}}
 $body='';try{if($Err.ErrorDetails -and $Err.ErrorDetails.Message){$body=[string]$Err.ErrorDetails.Message}}catch{}
 $sum='';if($body){try{$j=ConvertFrom-Json -InputObject $body;$sum=(@([string]$(Get-Prop $j 'errorCode'))+@(@(Get-Prop $j 'errorCauses')|ForEach-Object{[string]$(Get-Prop $_ 'errorSummary')})) -join ' '}catch{$sum=''}}
 if($sum.Length -gt 200){$sum=$sum.Substring(0,200)}
 return [pscustomobject]@{Status=$st;Response=$resp;Summary=$sum}
}
function Get-Read([string]$Url,[switch]$Allow404){
 Test-Endpoint 'GET' $Url
 for($attempt=1;$attempt -le 6;$attempt++){
  Wait-Turn $false
  try{
   $response=Invoke-WebRequest -Method GET -Uri $Url -Headers $script:headers -UseBasicParsing -TimeoutSec 60 -ErrorAction Stop
   $data=$null;if($response.Content){$data=ConvertFrom-Json -InputObject $response.Content}
   Watch-RateLimit $response
   return [pscustomobject]@{Status=[int]$response.StatusCode;Data=$data;Raw=[string]$response.Content;Link=(Get-Header $response 'Link');Date=(Get-Header $response 'Date')}
  }catch{
   if($_.Exception.Message -like 'Blocked*'){throw}
   $e=Get-ErrorStatus $_
   if($Allow404 -and $e.Status -eq 404){return [pscustomobject]@{Status=404;Data=$null;Raw='';Link='';Date=''}}
   if($attempt -eq 6 -or ($e.Status -ne 0 -and $e.Status -ne 408 -and $e.Status -ne 429 -and $e.Status -lt 500)){throw "HTTP_$($e.Status)"}
   $delay=[Math]::Min(120,5*$attempt*$attempt)
   if($e.Status -eq 429 -and $null -ne $e.Response){$rs=0L;if([long]::TryParse((Get-Header $e.Response 'X-Rate-Limit-Reset'),[ref]$rs) -and $rs -gt 0){$delay=[Math]::Max(2,[Math]::Min(600,$rs-[DateTimeOffset]::UtcNow.ToUnixTimeSeconds()+2))}}
   Write-Warning "GET HTTP $($e.Status); retry $attempt of 5 in ${delay}s";Start-Sleep -Seconds $delay
  }
 }
}
function Get-AllPages([string]$Url){
 $all=New-Object 'System.Collections.Generic.List[object]';$n=0;$seen=@{}
 while($Url){
  if($seen.ContainsKey($Url)){throw 'HTTP_REPEATED_PAGE'};$seen[$Url]=$true
  if(++$n -gt 50){throw 'HTTP_TOO_MANY_PAGES'}
  $r=Get-Read $Url
  foreach($x in @($r.Data)){if($null -ne $x){$all.Add($x)}}
  $Url='';foreach($part in ($r.Link -split ',')){$m=[regex]::Match($part,'<([^>]+)>\s*;\s*rel="?next"?');if($m.Success){$Url=$m.Groups[1].Value}}
 }
 return ,$all
}
function Send-Write([string]$Method,[string]$Url){
 # One attempt, never retried here. Status 0 = timeout or network error (outcome unknown).
 Test-Endpoint $Method $Url
 Wait-Turn $true
 try{
  if($Method -eq 'POST'){$response=Invoke-WebRequest -Method POST -Uri $Url -Headers $script:headers -Body '{}' -ContentType 'application/json' -UseBasicParsing -TimeoutSec 60 -ErrorAction Stop}
  else{$response=Invoke-WebRequest -Method DELETE -Uri $Url -Headers $script:headers -UseBasicParsing -TimeoutSec 60 -ErrorAction Stop}
  Watch-RateLimit $response
  return [pscustomobject]@{Status=[int]$response.StatusCode;Summary='';Reset=0L}
 }catch{
  if($_.Exception.Message -like 'Blocked*'){throw}
  $e=Get-ErrorStatus $_;$rs=0L
  if($null -ne $e.Response){[void][long]::TryParse((Get-Header $e.Response 'X-Rate-Limit-Reset'),[ref]$rs)}
  return [pscustomobject]@{Status=$e.Status;Summary=$e.Summary;Reset=$rs}
 }
}

# ================= Phase 2: token owner, clock, API token owners =================
$me=Get-Read ($base+'/api/v1/users/me')
$meId=[string]$(Get-Prop $me.Data 'id');if($meId -cnotmatch $IdPattern){throw 'STOP: could not identify the token owner'}
Step ("Token belongs to {0}; that account is never changed by this run" -f [string]$(Get-Prop (Get-Prop $me.Data 'profile') 'login'))
$okDate=[DateTimeOffset]::MinValue
if(-not $me.Date -or -not [DateTimeOffset]::TryParse($me.Date,[Globalization.CultureInfo]::InvariantCulture,[Globalization.DateTimeStyles]::AssumeUniversal,[ref]$okDate)){throw 'STOP: Okta did not return a Date header, so this PC clock cannot be checked'}
$skew=([DateTimeOffset]::UtcNow-$okDate).TotalSeconds
if([Math]::Abs($skew) -gt 300){throw ("STOP: this PC clock differs from Okta by {0:N0} seconds. Fix the clock first (the termination date rule depends on it)." -f $skew)}
$tokenCheck='SKIPPED'
if($needEvidence){
 if($ApiTokenOwnersCsv){$tokenCheck='FROM_FILE'}
 elseif(-not $SkipApiTokenCheck){
  try{foreach($t in (Get-AllPages ($base+'/api/v1/api-tokens'))){$v=[string]$(Get-Prop $t 'userId');if($v){$tokenOwners[$v]=$true}};$tokenCheck='LIVE'}
  catch{throw "STOP: could not read the org's API tokens ($($_.Exception.Message)). An account that owns an API token would break integrations when changed. Supply -ApiTokenOwnersCsv (exported by an admin who can see them) or pass -SkipApiTokenCheck to accept that risk."}
 }
 Step "API token owner check: $tokenCheck ($($tokenOwners.Count) owners)"
}

# ================= Phase 3: resolve unfinished changes from earlier runs =================
$open=New-Map
foreach($r in $ledger){if($r.Event -eq 'INTENT'){$open[$r.ActionId]=$r}elseif($endEvents -contains $r.Event){$open.Remove($r.ActionId)}}
foreach($k in @($open.Keys)){
 $r=$open[$k];$want=@{Suspend='SUSPENDED';Deactivate='DEPROVISIONED';Unsuspend='ACTIVE'}[$r.Action]
 Step "Resolving an unfinished $($r.Action) from an earlier run by reading the account first"
 $st='';try{$g=Get-Read ($base+'/api/v1/users/'+$r.OktaUserId) -Allow404;if($g.Status -eq 200){$st=[string]$(Get-Prop $g.Data 'status')}else{$st='NOT_FOUND'}}catch{$st='READ_FAILED'}
 if($st -eq 'READ_FAILED'){throw 'STOP: an unfinished change from an earlier run could not be checked (Okta read failed). Try again later.'}
 if($st -eq $want){Write-Ledger $k $r.OktaUserId $r.EmployeeId $r.Action 'RESOLVED_DONE' '' $r.StatusBefore $st 'checked on the next run' $r.SnapshotSha256}
 else{Write-Ledger $k $r.OktaUserId $r.EmployeeId $r.Action 'RESOLVED_NOT_DONE' '' $r.StatusBefore $st 'checked on the next run' $r.SnapshotSha256}
}

# ================= Eligibility (used for the plan AND again right before each change) =================
function Get-AdLive([string]$Emp){
 $found=New-Object 'System.Collections.Generic.List[object]';$failed=0
 foreach($s in $script:AdServers){
  if(-not $s){continue}
  $a=@{LDAPFilter="(employeeID=$Emp)";Properties=@('Enabled','SamAccountName','employeeID')};if($s -ne '.'){$a.Server=$s}
  try{foreach($x in @(Get-ADUser @a)){if($null -ne $x -and ([string]$(Get-Prop $x 'employeeID')) -eq $Emp){$found.Add($x)}}}catch{$failed++}
 }
 return [pscustomobject]@{Failed=$failed;Accounts=$found}
}
function Test-Eligible([string]$Id,[string]$Phase){
 $hold=New-List;$skip=New-List;$notes=New-List;$st='';$emp='';$userData=$null;$raw=''
 $m=$null;if($script:manifest.ContainsKey($Id)){$m=$script:manifest[$Id]}
 if($Id -cnotmatch $script:IdPattern){$hold.Add('OKTA_ID_NOT_FULL')}
 if($Id -ceq $script:meId){$hold.Add('TOKEN_OWNER_ACCOUNT')}
 if($script:needEvidence){
  if($null -eq $m){$hold.Add('NOT_IN_CLEARANCE_MANIFEST')}else{$emp=Get-Text $m 'EmployeeId'}
 }
 if($script:excludeIds.ContainsKey($Id) -or ($emp -and $script:excludeEmps.ContainsKey($emp))){$hold.Add('EXCLUDED_BY_LIST')}
 if($hold.Count -gt 0){return [pscustomobject]@{Id=$Id;Emp=$emp;Decision='HOLD';Hold=($hold -join ';');Skip='';Notes='';Status='';User=$null;Raw=''}}

 # --- live Okta read by full ID
 $g=$null;try{$g=Get-Read ($script:base+'/api/v1/users/'+$Id) -Allow404}catch{$hold.Add('READ_ERROR_'+$_.Exception.Message)}
 if($null -ne $g){
  if($g.Status -eq 404){$hold.Add('OKTA_NOT_FOUND')}
  else{
   $userData=$g.Data;$raw=$g.Raw;$st=[string]$(Get-Prop $userData 'status')
   $p=Get-Prop $userData 'profile'
   if([string]$(Get-Prop $userData 'id') -cne $Id){$hold.Add('OKTA_ID_DRIFT')}
   $tr=[string]$(Get-Prop $userData 'transitioningToStatus');if($tr){$hold.Add('OKTA_STATUS_IN_TRANSITION')}
   $liveEmp=([string]$(Get-Prop $p 'employeeNumber')).Trim()
   if($script:needEvidence -and $liveEmp -cne $emp){$hold.Add('OKTA_EMPLOYEE_NUMBER_CHANGED')}
   if(-not $script:needEvidence){$emp=$liveEmp}
   $marks=(@('login','firstName','lastName','displayName','nickName','userType')|ForEach-Object{[string]$(Get-Prop $p $_)}) -join ' '
   if($script:needEvidence -and $marks -match $script:ServiceRx){$hold.Add('POSSIBLE_SERVICE_OR_SHARED_ACCOUNT')}
   if($script:needEvidence -and $script:tokenOwners.ContainsKey($Id)){$hold.Add('OWNS_ACTIVE_API_TOKEN')}
   $known=@('ACTIVE','SUSPENDED','PASSWORD_EXPIRED','LOCKED_OUT','PROVISIONED','STAGED','RECOVERY','DEPROVISIONED')
   if($known -notcontains $st){$hold.Add('UNKNOWN_OKTA_STATUS')}
   # status rules per action
   $lastSusp=Get-LastDone $Id @('Suspend','Unsuspend');$lastDeact=Get-LastDone $Id @('Deactivate')
   if($script:Action -eq 'Suspend'){
    if($st -eq 'DEPROVISIONED'){$skip.Add('ALREADY_DEPROVISIONED')}
    elseif($st -eq 'SUSPENDED'){$skip.Add('ALREADY_SUSPENDED')}
    elseif($st -ne 'ACTIVE' -and $known -contains $st){$skip.Add('CANNOT_SUSPEND_STATUS_'+$st)}
    elseif($st -eq 'ACTIVE' -and $null -ne $lastSusp -and $lastSusp.Action -eq 'Suspend'){$hold.Add('UNSUSPENDED_BY_SOMEONE_ELSE')}
   }elseif($script:Action -eq 'Deactivate'){
    if($st -eq 'DEPROVISIONED'){$skip.Add('ALREADY_DEPROVISIONED')}
    elseif($null -ne $lastDeact){$hold.Add('REACTIVATED_BY_SOMEONE_ELSE')}
    elseif($st -eq 'ACTIVE'){
     if($null -ne $lastSusp -and $lastSusp.Action -eq 'Suspend'){$hold.Add('UNSUSPENDED_BY_SOMEONE_ELSE')}
     elseif($script:SoakDays -gt 0){$hold.Add('NOT_SUSPENDED_FIRST')}
    }
    elseif($st -eq 'SUSPENDED'){
     if($null -ne $lastSusp -and $lastSusp.Action -eq 'Suspend'){
      $when=[DateTime]::MinValue;[void][DateTime]::TryParse($lastSusp.Utc,[Globalization.CultureInfo]::InvariantCulture,[Globalization.DateTimeStyles]::AdjustToUniversal,[ref]$when)
      if(([DateTime]::UtcNow-$when).TotalDays -lt $script:SoakDays){$hold.Add('SOAK_NOT_FINISHED')}
     }else{$notes.Add('SUSPENDED_OUTSIDE_THIS_TOOL')}
    }
   }else{
    if($st -ne 'SUSPENDED'){$skip.Add('NOT_SUSPENDED_NOW_'+$st)}
    elseif($null -eq $lastSusp -or $lastSusp.Action -ne 'Suspend'){$hold.Add('NOT_SUSPENDED_BY_THIS_TOOL')}
   }
   if($script:needEvidence -and $null -ne $m){
    $was=Get-Text $m 'OktaStatus'
    if($was -and $was -ne 'ACTIVE' -and $st -eq 'ACTIVE' -and -not ($null -ne $lastSusp -and $lastSusp.Action -eq 'Unsuspend')){$hold.Add('REACTIVATED_SINCE_RECONCILIATION')}
   }
  }
 }
 if($script:needEvidence -and $emp){
  if($emp -cnotmatch $script:EmpPattern){$hold.Add('EMPLOYEE_ID_UNSAFE_CHARACTERS')}
  else{
   # --- current termination report
   $today=Get-BusinessToday;$latest=$null
   if(-not $script:srcDates.ContainsKey($emp)){$hold.Add('NOT_IN_CURRENT_TERMINATION_REPORT')}
   else{
    foreach($t in $script:srcDates[$emp]){
     $d=ConvertTo-TermDay $t
     if($null -eq $d){if(-not $hold.Contains('TERMINATION_DATE_MISSING_OR_INVALID')){$hold.Add('TERMINATION_DATE_MISSING_OR_INVALID')}}
     elseif($d -ge $today){if(-not $hold.Contains('TERMINATION_NOT_YET_PASSED')){$hold.Add('TERMINATION_NOT_YET_PASSED')}}
     if($null -ne $d -and ($null -eq $latest -or $d -gt $latest)){$latest=$d}
    }
    $mt=Get-Text $m 'TerminationDay';if($null -ne $latest -and $mt -and $mt -ne $latest.ToString('yyyy-MM-dd')){$notes.Add('TERMINATION_DATE_CHANGED_SINCE_RECONCILIATION')}
   }
   # --- recent sign-in (possible rehire)
   if($null -ne $userData -and $null -ne $latest){
    $ll=ConvertTo-BusinessDay (ConvertTo-IsoText (Get-Prop $userData 'lastLogin'))
    $from=$today.AddDays(-$script:RecentSignInDays)
    if($null -ne $ll -and $ll -ge $from -and $latest -lt $from){$hold.Add('POSSIBLE_REHIRE_RECENT_SIGN_IN')}
    if($null -ne $ll -and $ll -gt $latest){$notes.Add('SIGNED_IN_AFTER_TERMINATION')}
   }
   # --- live Okta search: every account with this employee number
   try{
    $q=$script:base+'/api/v1/users?search='+[uri]::EscapeDataString('profile.employeeNumber eq "'+$emp+'"')+'&limit=200'
    $found=Get-AllPages $q;$listed=$script:manifestByEmp[$emp];$mine=$false
    if($found.Count -gt 5){$hold.Add('EMPLOYEE_ID_PLACEHOLDER_SUSPECTED')}
    foreach($f in $found){
     $fid=[string]$(Get-Prop $f 'id');if($fid -ceq $Id){$mine=$true}
     if([string]$(Get-Prop $f 'status') -ne 'DEPROVISIONED' -and ($null -eq $listed -or -not $listed.Contains($fid))){if(-not $hold.Contains('NEW_OR_UNLISTED_OKTA_ACCOUNT_FOR_EMPLOYEE_ID')){$hold.Add('NEW_OR_UNLISTED_OKTA_ACCOUNT_FOR_EMPLOYEE_ID')}}
    }
    if(-not $mine -and $st -and $st -ne 'DEPROVISIONED'){$hold.Add('OKTA_SEARCH_DOES_NOT_SHOW_ACCOUNT')}
    if($found.Count -gt 1){$notes.Add('DUPLICATE_OKTA_ACCOUNTS')}
   }catch{$hold.Add('OKTA_SEARCH_FAILED_'+$_.Exception.Message)}
   # --- live AD
   $ad=Get-AdLive $emp;$n=$ad.Accounts.Count
   if($ad.Failed -gt 0){$hold.Add('AD_LOOKUP_FAILED')}
   elseif($n -gt 5){if(-not $hold.Contains('EMPLOYEE_ID_PLACEHOLDER_SUSPECTED')){$hold.Add('EMPLOYEE_ID_PLACEHOLDER_SUSPECTED')}}
   else{
    $en=@($ad.Accounts|Where-Object{$null -eq (Get-Prop $_ 'Enabled') -or [string]$(Get-Prop $_ 'Enabled') -ne 'False'}).Count
    if($en -gt 0){$hold.Add('AD_ACCOUNT_ENABLED_OR_UNREADABLE')}
    $was=Get-Text $m 'ADState'
    $okCount=$(if($was -eq 'DISABLED'){$n -eq 1}elseif($was -eq 'NO_AD_ACCOUNT_FOUND'){$n -eq 0}elseif($was -eq 'MULTIPLE_AD_ALL_DISABLED'){$n -gt 1}else{$false})
    if(-not $okCount){$hold.Add('AD_ACCOUNTS_CHANGED_SINCE_RECONCILIATION')}
    if($en -eq 0){if($n -eq 0){$notes.Add('NO_AD_ACCOUNT')}elseif($n -gt 1){$notes.Add('ALL_AD_ACCOUNTS_DISABLED')}else{$notes.Add('AD_DISABLED')}}
   }
  }
 }
 # --- admin roles: recorded, never a blocker (plan only, to save calls)
 if($Phase -eq 'PLAN' -and $script:needEvidence -and $null -ne $userData){
  try{$rr=Get-Read ($script:base+'/api/v1/users/'+$Id+'/roles');$types=@(@($rr.Data)|Where-Object{$null -ne $_}|ForEach-Object{[string]$(Get-Prop $_ 'type')});if($types.Count -gt 0){$notes.Add('ADMIN_ROLE:'+(($types|Sort-Object -Unique) -join '+'))}}catch{$notes.Add('ADMIN_NOT_CHECKED')}
 }
 $dec=$(if($hold.Count -gt 0){'HOLD'}elseif($skip.Count -gt 0){'SKIP'}else{'PROCEED'})
 return [pscustomobject]@{Id=$Id;Emp=$emp;Decision=$dec;Hold=($hold -join ';');Skip=($skip -join ';');Notes=($notes -join ';');Status=$st;User=$userData;Raw=$raw}
}

# ================= Phase 4: plan =================
$cands=New-Object 'System.Collections.Generic.List[string]'
if($pilot){foreach($v in $pilot){$cands.Add($v)}}
elseif($needEvidence){foreach($v in @($manifest.Keys|Sort-Object)){$cands.Add([string]$v)}}
else{
 $ids=New-Map;foreach($r in $ledger){if($r.Action -eq 'Suspend' -or $r.Action -eq 'Unsuspend'){$ids[$r.OktaUserId]=$true}}
 foreach($v in @($ids.Keys|Sort-Object)){$l=Get-LastDone ([string]$v) @('Suspend','Unsuspend');if($null -ne $l -and $l.Action -eq 'Suspend'){$cands.Add([string]$v)}}
}
Step "Planning: up to $MaxAccounts accounts from $($cands.Count) candidates (each is read live)"
$plan=New-Object 'System.Collections.Generic.List[object]';$ready=New-Object 'System.Collections.Generic.List[object]';$checked=0
foreach($id in $cands){
 if($ready.Count -ge $MaxAccounts){break}
 $checked++
 $e=Test-Eligible $id 'PLAN'
 $plan.Add([pscustomobject][ordered]@{OktaUserId=$id;EmployeeId=$e.Emp;OktaStatus=$e.Status;Decision=$e.Decision;HoldReasons=$e.Hold;SkipReasons=$e.Skip;Notes=$e.Notes})
 if($e.Decision -eq 'PROCEED'){$ready.Add($e)}
 if(($checked % 25) -eq 0){Step "Planning: $checked checked, $($ready.Count) ready"}
}
$plan|Export-Csv -LiteralPath (Join-Path $exec 'plan.csv') -NoTypeInformation -Encoding UTF8
$hc=@($plan|Where-Object{$_.Decision -eq 'HOLD'}).Count;$sc=@($plan|Where-Object{$_.Decision -eq 'SKIP'}).Count
Step ("Plan: {0} checked | {1} ready to {2} | {3} held | {4} skipped (already done or not applicable). Details: plan.csv" -f $checked,$ready.Count,$Action.ToLowerInvariant(),$hc,$sc)
$reasonCounts=[ordered]@{};foreach($p in $plan){foreach($x in @(([string]$p.HoldReasons+';'+[string]$p.SkipReasons) -split ';'|Where-Object{$_})){$k=($x -replace '_HTTP_\d+$','_HTTP_x');if($reasonCounts.Contains($k)){$reasonCounts[$k]++}else{$reasonCounts[$k]=1}}}
foreach($k in $reasonCounts.Keys){Write-Host ("   {0,-48} {1}" -f $k,$reasonCounts[$k])}

$results=New-Object 'System.Collections.Generic.List[object]';$restore=New-Object 'System.Collections.Generic.List[object]';$halt=''
if(-not $Execute){Step 'PLAN ONLY: nothing was changed. Re-run with -Execute to make the changes.'}
elseif($ready.Count -eq 0){Step 'Nothing is ready to change.'}
else{
 # ================= Phase 5: confirm =================
 $phrase=('{0} {1}' -f $Action.ToUpperInvariant(),$ready.Count)
 Write-Host ''
 Write-Host ("About to {0} {1} Okta account(s) in org {2} ({3})." -f $Action.ToUpperInvariant(),$ready.Count,$ExpectedOrgId,$base) -ForegroundColor Yellow
 if($Action -eq 'Deactivate'){Write-Host 'Deactivation removes direct app assignments; apps with provisioning may disable or delete the account downstream. Reactivating does not restore direct assignments.' -ForegroundColor Yellow}
 Write-Host "Each account is checked again right before it is changed. Type exactly: $phrase" -ForegroundColor Yellow
 $typed=Read-Host 'Confirm';$typed=[string]$typed
 if($typed.Trim() -cne $phrase){Step 'Confirmation did not match. Nothing was changed.';$halt='NOT_CONFIRMED'}
 else{
  # ================= Phase 6: change, one account at a time =================
  $fails=0;$i=0
  foreach($r in $ready){
   $i++
   if((Test-Path -LiteralPath (Join-Path $OutputRoot 'STOP')) -or (Test-Path -LiteralPath (Join-Path $exec 'STOP'))){$halt='STOP_FILE';break}
   $out=[ordered]@{OktaUserId=$r.Id;EmployeeId=$r.Emp;Outcome='';StatusBefore='';StatusAfter='';Http='';Detail='';ActionId=''}
   $f=Test-Eligible $r.Id 'FINAL'
   $out.StatusBefore=$f.Status
   if($f.Decision -ne 'PROCEED'){$out.Outcome=$(if($f.Decision -eq 'SKIP'){'SKIPPED_AT_FINAL_CHECK'}else{'HELD_AT_FINAL_CHECK'});$out.Detail=($f.Hold+' '+$f.Skip).Trim();$results.Add([pscustomobject]$out);continue}
   # snapshot
   $aid=[guid]::NewGuid().ToString();$out.ActionId=$aid
   $snap=[ordered]@{ActionId=$aid;Action=$Action;TakenUtc=[DateTime]::UtcNow.ToString('o');OktaUserId=$r.Id;EmployeeId=$f.Emp;User=$f.User;Groups=@();Apps=@()}
   $snapOk=$true
   try{
    $snap.Groups=@((Get-AllPages ($base+'/api/v1/users/'+$r.Id+'/groups'))|ForEach-Object{[ordered]@{id=[string]$(Get-Prop $_ 'id');name=[string]$(Get-Prop (Get-Prop $_ 'profile') 'name');type=[string]$(Get-Prop $_ 'type')}})
    $apps=Get-AllPages ($base+'/api/v1/apps?filter='+[uri]::EscapeDataString('user.id eq "'+$r.Id+'"')+'&limit=200')
    $snap.Apps=@($apps|ForEach-Object{
     $appId=[string]$(Get-Prop $_ 'id');$scope='UNKNOWN'
     if($appId -cmatch '^0oa[A-Za-z0-9]{17}$'){try{$au=Get-Read ($base+'/api/v1/apps/'+$appId+'/users/'+$r.Id) -Allow404;$scope=[string]$(Get-Prop $au.Data 'scope')}catch{$scope='UNKNOWN'}}
     [ordered]@{id=$appId;label=[string]$(Get-Prop $_ 'label');name=[string]$(Get-Prop $_ 'name');scope=$scope}})
   }catch{$snapOk=$false}
   if(-not $snapOk){$out.Outcome='HELD_SNAPSHOT_FAILED';$results.Add([pscustomobject]$out);$fails++;if($fails -ge $StopAfterConsecutiveFailures){$halt='TOO_MANY_FAILURES';break};continue}
   $snapPath=Join-Path (Join-Path $exec 'snapshots') ($r.Id+'-'+$aid+'.json');Save-Json $snap $snapPath
   $sha=(Get-FileHash -LiteralPath $snapPath -Algorithm SHA256).Hash
   Write-Ledger $aid $r.Id $f.Emp $Action 'INTENT' '' $f.Status '' 'about to send' $sha
   # send
   $verb=@{Suspend='suspend';Deactivate='deactivate';Unsuspend='unsuspend'}[$Action]
   $url=$base+'/api/v1/users/'+$r.Id+'/lifecycle/'+$verb;if($Action -eq 'Deactivate'){$url+='?sendEmail=false'}
   $outcome='';$lastHttp='';$detail=''
   for($try=1;$try -le 3 -and -not $outcome;$try++){
    $w=Send-Write 'POST' $url;$lastHttp=[string]$w.Status;$detail=$w.Summary
    if($w.Status -eq 401 -or $w.Status -eq 403){$outcome='STOPPED';$halt="HTTP_$($w.Status)_ON_CHANGE";break}
    if($w.Status -ge 200 -and $w.Status -lt 300){
     $ok=$false;for($v=1;$v -le 6;$v++){try{$gr=Get-Read ($base+'/api/v1/users/'+$r.Id) -Allow404;$now=[string]$(Get-Prop $gr.Data 'status');$out.StatusAfter=$now;if($now -eq $target -and -not [string]$(Get-Prop $gr.Data 'transitioningToStatus')){$ok=$true;break}}catch{};Start-Sleep -Seconds 5}
     $outcome=$(if($ok){'VERIFIED'}else{'NOT_VERIFIED'});break
    }
    # error or unknown: read before deciding anything
    $now='';try{$gr=Get-Read ($base+'/api/v1/users/'+$r.Id) -Allow404;if($gr.Status -eq 200){$now=[string]$(Get-Prop $gr.Data 'status')}else{$now='NOT_FOUND'}}catch{$now='READ_FAILED'}
    $out.StatusAfter=$now
    if($now -eq $target){$outcome=$(if($w.Status -eq 404 -or ($w.Status -eq 400 -and $try -eq 1)){'ALREADY_DONE'}else{'VERIFIED_AFTER_AMBIGUOUS'});break}
    if($w.Status -eq 429){$s=[Math]::Max(2,[Math]::Min(600,$w.Reset-[DateTimeOffset]::UtcNow.ToUnixTimeSeconds()+2));Step "Okta rate limit on a change; waiting ${s}s, then checking the account again";Start-Sleep -Seconds $s;continue}
    if($w.Status -eq 0 -or $w.Status -eq 408 -or $w.Status -ge 500){if($now -eq 'READ_FAILED'){$outcome='UNCERTAIN';break};Start-Sleep -Seconds (10*$try);continue}
    $outcome='FAILED';break
   }
   if(-not $outcome){$outcome='UNCERTAIN'}
   if($outcome -ne 'STOPPED'){Write-Ledger $aid $r.Id $f.Emp $Action $outcome $lastHttp $f.Status $out.StatusAfter $detail $sha}
   else{Write-Ledger $aid $r.Id $f.Emp $Action 'FAILED' $lastHttp $f.Status '' $detail $sha}
   $out.Outcome=$outcome;$out.Http=$lastHttp;$out.Detail=$detail
   if($doneEvents -contains $outcome){
    $fails=0
    if($Action -eq 'Suspend' -and -not $KeepSessions){
     $d=Send-Write 'DELETE' ($base+'/api/v1/users/'+$r.Id+'/sessions?oauthTokens=true')
     $sv=$(if($d.Status -ge 200 -and $d.Status -lt 300){'SESSIONS_ENDED'}else{"SESSIONS_NOT_ENDED_HTTP_$($d.Status)"});$out.Detail=($out.Detail+' '+$sv).Trim()
     Write-Ledger $aid $r.Id $f.Emp $Action 'SESSIONS' ([string]$d.Status) '' '' $sv $sha
    }
    $direct=@($snap.Apps|Where-Object{$_.scope -eq 'USER'})
    $how=@{Suspend='Run this engine with -Action Unsuspend (fully reversible: app assignments were kept).';Deactivate='Activate the user in Okta (status becomes PROVISIONED and the person sets up again). Groups were kept, so group-based apps return; re-add the direct app assignments listed here. Downstream accounts that apps disabled or deleted are not restored by Okta.';Unsuspend='Run this engine with -Action Suspend again if needed.'}[$Action]
    $restore.Add([pscustomobject][ordered]@{OktaUserId=$r.Id;EmployeeId=$f.Emp;Done=$Action;StatusBefore=$f.Status;HowToReverse=$how;DirectAppAssignments=(($direct|ForEach-Object{$_.label+' ('+$_.id+')'}) -join '; ');GroupCount=@($snap.Groups).Count;Snapshot=(Split-Path -Leaf $snapPath);SnapshotSha256=$sha})
   }else{$fails++}
   $results.Add([pscustomobject]$out)
   Step ("{0} of {1}: {2}" -f $i,$ready.Count,$outcome)
   if($halt){break}
   if($fails -ge $StopAfterConsecutiveFailures){$halt='TOO_MANY_FAILURES';break}
  }
  foreach($r in $ready){if(-not @($results|Where-Object{$_.OktaUserId -ceq $r.Id}).Count){$results.Add([pscustomobject][ordered]@{OktaUserId=$r.Id;EmployeeId=$r.Emp;Outcome='NOT_ATTEMPTED';StatusBefore='';StatusAfter='';Http='';Detail=$halt;ActionId=''})}}
 }
}

# ================= Phase 7: reports =================
if($results.Count -gt 0){$results|Export-Csv -LiteralPath (Join-Path $exec 'results.csv') -NoTypeInformation -Encoding UTF8}
if($restore.Count -gt 0){$restore|Export-Csv -LiteralPath (Join-Path $exec 'restore-plan.csv') -NoTypeInformation -Encoding UTF8}
$oc=[ordered]@{};foreach($x in $results){if($oc.Contains($x.Outcome)){$oc[$x.Outcome]++}else{$oc[$x.Outcome]=1}}
$lines=New-Object 'System.Collections.Generic.List[string]'
$lines.Add("Okta leaver deactivation engine v$Version | action $Action | $(if($Execute){'EXECUTE'}else{'PLAN ONLY'}) | $([DateTime]::UtcNow.ToString('yyyy-MM-dd HH:mm')) UTC")
$lines.Add("Candidates checked $checked | ready $($ready.Count) | held $hc | skipped $sc")
foreach($k in $reasonCounts.Keys){$lines.Add("  reason $k = $($reasonCounts[$k])")}
foreach($k in $oc.Keys){$lines.Add("  outcome $k = $($oc[$k])")}
$lines.Add("Okta requests $requests (changes $writes) | API token check $tokenCheck | stopped early: $(if($halt){$halt}else{'no'})")
$lines|Set-Content -LiteralPath (Join-Path $exec 'aggregate-summary.txt') -Encoding UTF8
$runInfo.FinishedUtc=[DateTime]::UtcNow.ToString('o');$runInfo.Halt=$halt;$runInfo.Outcomes=$oc;Save-Json $runInfo (Join-Path $exec 'run.json')
Write-Host ''
foreach($l in $lines){Write-Host $l}
if($halt -and $halt -ne 'NOT_CONFIRMED'){Write-Host "STOPPED EARLY: $halt. Every finished change is in the ledger; run again to continue (unfinished changes are checked first)." -ForegroundColor Red}
Step "Done. Folder: $exec"
}finally{if($null -ne $engineLock){$engineLock.Dispose()}}
````
