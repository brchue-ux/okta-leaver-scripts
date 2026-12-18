# Run-LeaverReconcile.ps1: Launcher (read-only copy for review)

This is a text copy for reading and review only. **Do not run it, and do not rebuild a script from it.**
Run only the real `Run-LeaverReconcile.ps1`, installed with the update command. Its fingerprint must be:

`3B8CD518BACEADBDB4E8DF42C67759CE9056932A6CFDC052D0650C89FB40BC41`

````powershell
# Run-LeaverReconcile | Windows PowerShell 5.1 | launcher for Invoke-OktaLeaverReconcile (READ-ONLY)
#
# Usage (from the folder holding this file, the main script and leaver-config.psd1):
#   .\Run-LeaverReconcile.ps1 -PreflightOnly   checks the config and input files offline; touches nothing
#   .\Run-LeaverReconcile.ps1                  preflight, then offers to resume an unfinished run or start a new one
#
# Preflight is offline: no network call, no token, no run folder. It stops on a missing or placeholder value,
# a missing file or column, or an unknown time zone, and shows how the termination dates parse with your format.
[CmdletBinding()]
param(
 [string]$ConfigPath='',
 [string]$ScriptPath='',
 [switch]$PreflightOnly
)
$ErrorActionPreference='Stop';Set-StrictMode -Version 2
if(-not $ConfigPath){$ConfigPath=Join-Path $PSScriptRoot 'leaver-config.psd1'}
if(-not $ScriptPath){$ScriptPath=Join-Path $PSScriptRoot 'Invoke-OktaLeaverReconcile-v1.7.ps1'}
function Stop-Pre([string]$Msg){Write-Host "PREFLIGHT STOP: $Msg" -ForegroundColor Red;exit 1}

if(-not(Test-Path -LiteralPath $ConfigPath -PathType Leaf)){Stop-Pre "config file not found: $ConfigPath"}
if(-not(Test-Path -LiteralPath $ScriptPath -PathType Leaf)){Stop-Pre "main script not found: $ScriptPath"}
$cfg=Import-PowerShellDataFile -LiteralPath $ConfigPath

# ---- required values present and not placeholders
$required=@('OktaUrl','ExpectedOrgId','TerminationCsv','AdEvidenceCsv','EmployeeIdColumn','TerminationDateColumn','AdEmployeeIdColumn','TerminationDateFormat','BusinessTimeZone','AllowedStatuses')
$bad=@()
foreach($k in $required){
 if(-not $cfg.ContainsKey($k)){$bad+="$k (missing)";continue}
 $v=[string]$cfg[$k]
 if(-not $v.Trim()){$bad+="$k (blank)"}elseif($v -match 'CHANGE_ME'){$bad+="$k (still CHANGE_ME)"}
}
if($bad.Count -gt 0){Stop-Pre ("fill in leaver-config.psd1: "+($bad -join ', '))}
function Get-Cfg([string]$Key,$Default){if($cfg.ContainsKey($Key)){return $cfg[$Key]};return $Default}

$u=$null;if(-not [uri]::TryCreate([string]$cfg.OktaUrl,[UriKind]::Absolute,[ref]$u) -or $u.Scheme -ne 'https' -or $u.AbsolutePath -ne '/' -or $u.Query){Stop-Pre 'OktaUrl must be the bare https base URL, e.g. https://yourorg.okta.com'}
if(-not ([string]$cfg.ExpectedOrgId).StartsWith('00o')){Stop-Pre 'ExpectedOrgId must be the Okta org ID (starts with 00o)'}
foreach($k in @('TerminationCsv','AdEvidenceCsv')){if(-not(Test-Path -LiteralPath ([string]$cfg[$k]) -PathType Leaf)){Stop-Pre "$k file not found: $($cfg[$k])"}}
$adminCsv=Get-Cfg 'AdminEvidenceCsv' '';$adminCsv=[string]$adminCsv
if($adminCsv -and -not(Test-Path -LiteralPath $adminCsv -PathType Leaf)){Stop-Pre "AdminEvidenceCsv file not found: $adminCsv"}

$tz=$null;try{$tz=[TimeZoneInfo]::FindSystemTimeZoneById([string]$cfg.BusinessTimeZone)}catch{}
if($null -eq $tz){Stop-Pre "BusinessTimeZone '$($cfg.BusinessTimeZone)' is not a Windows time zone ID (example: 'Eastern Standard Time')"}
$formats=[string[]]@(([string]$cfg.TerminationDateFormat) -split ';'|ForEach-Object{$_.Trim()}|Where-Object{$_})

# ---- termination report: columns, IDs, dates
$term=@(Import-Csv -LiteralPath $cfg.TerminationCsv)
if($term.Count -lt 1){Stop-Pre 'termination report is empty'}
$tcols=@($term[0].PSObject.Properties.Name)
foreach($k in @('EmployeeIdColumn','TerminationDateColumn')){if($tcols -notcontains [string]$cfg[$k]){Stop-Pre ("termination report has no '{0}' column ({1}). Columns found: {2}" -f $cfg[$k],$k,($tcols -join ', '))}}
$ad=@(Import-Csv -LiteralPath $cfg.AdEvidenceCsv)
if($ad.Count -lt 1){Stop-Pre 'AD evidence file is empty'}
$acols=@($ad[0].PSObject.Properties.Name)
if($acols -notcontains [string]$cfg.AdEmployeeIdColumn){Stop-Pre ("AD evidence file has no '{0}' column. Columns found: {1}" -f $cfg.AdEmployeeIdColumn,($acols -join ', '))}

$today=[TimeZoneInfo]::ConvertTimeFromUtc([DateTime]::UtcNow,$tz).Date
$n=[ordered]@{PASSED=0;NOT_YET_PASSED=0;MISSING=0;INVALID=0};$invalidSamples=@();$dayOver12=$false
$ids=@{};$blank=0;$repeated=0
foreach($r in $term){
 $e=([string]$r.($cfg.EmployeeIdColumn)).Trim()
 if(-not $e){$blank++}elseif($ids.ContainsKey($e)){$repeated++}else{$ids[$e]=1}
 $t=([string]$r.($cfg.TerminationDateColumn)).Trim()
 if(-not $t){$n.MISSING++;continue}
 $d=[datetime]::MinValue
 if([datetime]::TryParseExact($t,$formats,[Globalization.CultureInfo]::InvariantCulture,[Globalization.DateTimeStyles]::None,[ref]$d)){
  if($d.Day -gt 12){$dayOver12=$true}
  if($d.Date -lt $today){$n.PASSED++}else{$n.NOT_YET_PASSED++}
 }else{$n.INVALID++;if($invalidSamples.Count -lt 5 -and $invalidSamples -notcontains $t){$invalidSamples+=$t}}
}

Write-Host ''
Write-Host '==== Preflight (offline, nothing contacted) ===='
Write-Host ("Okta org            {0}  (must resolve to org ID {1})" -f $cfg.OktaUrl,$cfg.ExpectedOrgId)
Write-Host ("Termination report  {0} rows | blank ID {1} | repeated-ID rows {2}" -f $term.Count,$blank,$repeated)
Write-Host ("AD evidence file    {0} rows" -f $ad.Count)
Write-Host ("Business date       {0} ({1})" -f $today.ToString('yyyy-MM-dd'),$tz.Id)
Write-Host ("Date format(s)      {0}" -f ($formats -join ' ; '))
Write-Host ("Termination dates   passed {0} | today or later (excluded) {1} | missing {2} | invalid {3}" -f $n.PASSED,$n.NOT_YET_PASSED,$n.MISSING,$n.INVALID)
if($invalidSamples.Count -gt 0){Write-Host ("  examples that did not match the format: {0}" -f ($invalidSamples -join ' | '))}
if($n.INVALID -gt 0 -and $n.INVALID -ge [Math]::Max(1,[Math]::Floor($term.Count/2))){Write-Warning 'Half or more of the dates do not match TerminationDateFormat. The format is probably wrong; fix it before running.'}
foreach($f in $formats){if($f -match 'd' -and $f -match 'M' -and $f -match '/' -and -not $dayOver12 -and $n.PASSED+$n.NOT_YET_PASSED -gt 0){Write-Warning "No date has a day above 12, so day/month order in '$f' cannot be confirmed from the data. Check the source."}}
Write-Host ("Allowed statuses    {0}" -f $cfg.AllowedStatuses)
$capture=Get-Cfg 'CaptureAccess' $true;$capture=[bool]$capture
Write-Host ("Capture access      {0}" -f $capture)
$skipAdmin=Get-Cfg 'SkipAdminRoleCheck' $false;$skipAdmin=[bool]$skipAdmin
Write-Host ("Admin role check    {0}" -f $(if($adminCsv){'from admin export file (no per-user reads)'}elseif($skipAdmin){'skipped'}else{'per-user live read'}))
$multiCfg=Get-Cfg 'AdMultiAccountCsv' '';$multiCfg=[string]$multiCfg;$multiCsv=''
if($multiCfg -eq 'none'){Write-Host 'Multi-AD lookup     off (AdMultiAccountCsv = none)'}
elseif($multiCfg){if(-not(Test-Path -LiteralPath $multiCfg -PathType Leaf)){Stop-Pre "AdMultiAccountCsv file not found: $multiCfg"};$multiCsv=$multiCfg}
else{
 $or0=Get-Cfg 'OutputRoot' '';$or0=[string]$or0;if(-not $or0 -and $env:USERPROFILE){$or0=Join-Path $env:USERPROFILE 'OktaLeaverReconcile'}
 if($or0 -and (Test-Path -LiteralPath $or0)){$mf=@(Get-ChildItem -LiteralPath $or0 -Directory -Filter 'run-*'|ForEach-Object{Get-Item -LiteralPath (Join-Path $_.FullName 'multi-ad-employees.csv') -ErrorAction SilentlyContinue}|Where-Object{$_}|Sort-Object LastWriteTimeUtc -Descending);if($mf.Count -gt 0){$multiCsv=$mf[0].FullName}}
}
if($multiCsv){$age=([DateTime]::UtcNow-(Get-Item -LiteralPath $multiCsv).LastWriteTimeUtc).TotalDays;Write-Host ("Multi-AD lookup     {0} ({1:N1} days old{2})" -f $multiCsv,$age,$(if($age -gt 7){'; older than 7 days, the reconciliation will ignore it - run Get-MultiAdAccounts.ps1 again'}else{''}))}
elseif($multiCfg -ne 'none'){Write-Host 'Multi-AD lookup     none found (run Get-MultiAdAccounts.ps1 after a reconciliation to add it)'}
$reuseShow=Get-Cfg 'ReuseSameDayIndex' $true
Write-Host ("Reuse today's index {0}" -f [bool]$reuseShow)
if($PreflightOnly){Write-Host 'PREFLIGHT OK (preflight only; nothing started)';return}

# ---- resume an unfinished run?
$outRoot=Get-Cfg 'OutputRoot' '';$outRoot=[string]$outRoot;if(-not $outRoot){$outRoot=Join-Path $env:USERPROFILE 'OktaLeaverReconcile'}
$resume=''
if(Test-Path -LiteralPath $outRoot){
 $last=@(Get-ChildItem -LiteralPath $outRoot -Directory -Filter 'run-*'|Sort-Object Name -Descending)|Select-Object -First 1
 if($null -ne $last -and -not(Test-Path -LiteralPath (Join-Path $last.FullName 'summary.json'))){
  Write-Host ''
  Write-Host ("QUESTION: an unfinished run was found: {0}. Resume it? Type y (or just press Enter) to resume, n for a new run." -f $last.FullName) -ForegroundColor Yellow
  $a=Read-Host 'Resume [Y/n]'
  if($a -notmatch '^(n|no)$'){$resume=$last.FullName}
 }
}
Write-Host ''
Write-Host $(if($resume){'QUESTION: resume the read-only run now? Type y and press Enter.'}else{'QUESTION: start a new read-only run now? Type y and press Enter.'}) -ForegroundColor Yellow
$go=Read-Host 'Start [y/N]'
if($go -notmatch '^(y|yes)$'){Write-Host 'Not started.';return}

$p=@{
 TerminationCsv=[string]$cfg.TerminationCsv;AdEvidenceCsv=[string]$cfg.AdEvidenceCsv;OktaUrl=[string]$cfg.OktaUrl;ExpectedOrgId=[string]$cfg.ExpectedOrgId
 BusinessTimeZone=[string]$cfg.BusinessTimeZone;TerminationDateFormat=[string]$cfg.TerminationDateFormat
 EmployeeIdColumn=[string]$cfg.EmployeeIdColumn;TerminationDateColumn=[string]$cfg.TerminationDateColumn;AdEmployeeIdColumn=[string]$cfg.AdEmployeeIdColumn
 AllowedStatuses=[string]$cfg.AllowedStatuses;OutputRoot=$outRoot
 EstimatedUsers=125000;MaxRequestsPerMinute=300
}
$v=Get-Cfg 'EstimatedUsers' 125000;$p.EstimatedUsers=[int]$v
$v=Get-Cfg 'MaxRequestsPerMinute' 300;$p.MaxRequestsPerMinute=[int]$v
if($adminCsv){$p.AdminEvidenceCsv=$adminCsv}
if($capture){$p.CaptureAccess=$true}
if($skipAdmin){$p.SkipAdminRoleCheck=$true}
if($multiCsv){$p.AdMultiAccountCsv=$multiCsv}
$reuseIdx=Get-Cfg 'ReuseSameDayIndex' $true;if([bool]$reuseIdx){$p.ReuseSameDayIndex=$true}
if($resume){$p.ResumeRunFolder=$resume}
Write-Host 'Starting. Each step prints a timestamped line; the token is asked for after the Okta org check.'
& $ScriptPath @p
````
