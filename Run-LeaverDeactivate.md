# Run-LeaverDeactivate.ps1: Deactivation launcher (read-only copy for review)

This is a text copy for reading and review only. **Do not run it, and do not rebuild a script from it.**
Run only the real `Run-LeaverDeactivate.ps1`, installed with the update command. Its fingerprint must be:

`0FB323B512BFF2FCF20FAC6C6C45C5B3F20204717B5946FD5624C1F928B4E230`

````powershell
# Run-LeaverDeactivate | Windows PowerShell 5.1 | launcher for Invoke-OktaLeaverDeactivate (CHANGES ACCOUNTS only on request)
#
# Run it in PowerShell ISE:  Set-ExecutionPolicy -Scope Process Bypass -Force; & C:\Temp\7.2\Run-LeaverDeactivate.ps1
# It reads leaver-config.psd1 (the same file as the reconciliation), finds the newest FINISHED reconciliation run,
# asks a few questions, then always builds a read-only plan first. Accounts change only if you chose to make changes
# AND you type the exact confirmation shown after the plan (for example: SUSPEND 25).
#
# Optional config keys (add them to leaver-config.psd1 to skip the questions):
#   AdServers         = 'domain1;domain2'   AD domains to check live (required for Suspend/Deactivate)
#   ExclusionCsv      = 'C:\...\exclude.csv' accounts never to touch (columns OktaUserId and/or EmployeeId), e.g. legal hold
#   ApiTokenOwnersCsv = ''                  list of API token owners (UserId column) if your token cannot read API tokens
#   SkipApiTokenCheck = $false              $true accepts the risk of breaking an integration that runs on a leaver's token
#   SoakDays          = 3                   days between suspending an ACTIVE account and deactivating it
#   DeactivateOutputRoot = ''               '' = %USERPROFILE%\OktaLeaverDeactivate
[CmdletBinding()]
param(
 [string]$ConfigPath='',
 [string]$ScriptPath='',
 [string]$OutputRoot=''
)
$ErrorActionPreference='Stop';Set-StrictMode -Version 2
if(-not $ConfigPath){$ConfigPath=Join-Path $PSScriptRoot 'leaver-config.psd1'}
if(-not $ScriptPath){$ScriptPath=Join-Path $PSScriptRoot 'Invoke-OktaLeaverDeactivate-v1.0.ps1'}
function Stop-Pre([string]$Msg){Write-Host "STOP: $Msg" -ForegroundColor Red;exit 1}
function Ask([string]$Question,[string]$Prompt){Write-Host '';Write-Host "QUESTION: $Question" -ForegroundColor Yellow;$a=Read-Host $Prompt;if($null -eq $a){return ''};return ([string]$a).Trim()}
if(-not(Test-Path -LiteralPath $ConfigPath -PathType Leaf)){Stop-Pre "config file not found: $ConfigPath"}
if(-not(Test-Path -LiteralPath $ScriptPath -PathType Leaf)){Stop-Pre "engine script not found: $ScriptPath"}
$cfg=Import-PowerShellDataFile -LiteralPath $ConfigPath
function Get-Cfg([string]$Key,$Default){if($cfg.ContainsKey($Key)){return $cfg[$Key]};return $Default}
foreach($k in @('OktaUrl','ExpectedOrgId','TerminationCsv','EmployeeIdColumn','TerminationDateColumn','TerminationDateFormat','BusinessTimeZone')){
 $v=Get-Cfg $k '';$v=[string]$v;if(-not $v.Trim() -or $v -match 'CHANGE_ME'){Stop-Pre "fill in $k in leaver-config.psd1"}
}

# ---- newest finished reconciliation run
$recRoot=Get-Cfg 'OutputRoot' '';$recRoot=[string]$recRoot;if(-not $recRoot){$recRoot=Join-Path $env:USERPROFILE 'OktaLeaverReconcile'}
$rec=$null
if(Test-Path -LiteralPath $recRoot){$rec=@(Get-ChildItem -LiteralPath $recRoot -Directory -Filter 'run-*'|Where-Object{Test-Path -LiteralPath (Join-Path $_.FullName 'summary.json')}|Sort-Object Name -Descending)|Select-Object -First 1}
Write-Host ''
Write-Host '==== Okta leaver deactivation ===='
Write-Host ("Okta org              {0}  (must resolve to org ID {1})" -f $cfg.OktaUrl,$cfg.ExpectedOrgId)
Write-Host ("Termination report    {0}  (use the NEWEST HR file: anyone missing from it is held)" -f $cfg.TerminationCsv)
if($null -ne $rec){
 $m=@(Import-Csv -LiteralPath (Join-Path $rec.FullName 'clearance-manifest.csv')|Where-Object{$_.WouldClear -eq 'YES'}).Count
 Write-Host ("Reconciliation run    {0} ({1} cleared accounts, finished {2:yyyy-MM-dd HH:mm})" -f $rec.FullName,$m,(Get-Item -LiteralPath (Join-Path $rec.FullName 'summary.json')).LastWriteTime)
}else{Write-Host 'Reconciliation run    none finished yet (needed for Suspend and Deactivate)'}
$outRoot=$OutputRoot;if(-not $outRoot){$outRoot=Get-Cfg 'DeactivateOutputRoot' '';$outRoot=[string]$outRoot};if(-not $outRoot){$outRoot=Join-Path $env:USERPROFILE 'OktaLeaverDeactivate'}
Write-Host ("Ledger and results    {0}" -f $outRoot)

$a=Ask 'what do you want to do? 1 = Suspend (reversible)  2 = Deactivate  3 = Un-suspend accounts this tool suspended' 'Choose 1, 2 or 3'
$action=@{'1'='Suspend';'2'='Deactivate';'3'='Unsuspend'}[$a]
if(-not $action){Stop-Pre 'no action chosen; nothing started'}
$p=@{Action=$action;OktaUrl=[string]$cfg.OktaUrl;ExpectedOrgId=[string]$cfg.ExpectedOrgId;BusinessTimeZone=[string]$cfg.BusinessTimeZone;OutputRoot=$outRoot}
if($action -ne 'Unsuspend'){
 if($null -eq $rec){Stop-Pre 'run the reconciliation first (Run-LeaverReconcile.ps1); this engine only acts on its cleared accounts'}
 $p.ReconcileRunFolder=$rec.FullName;$p.TerminationCsv=[string]$cfg.TerminationCsv;$p.TerminationDateFormat=[string]$cfg.TerminationDateFormat
 $p.EmployeeIdColumn=[string]$cfg.EmployeeIdColumn;$p.TerminationDateColumn=[string]$cfg.TerminationDateColumn
 $ads=Get-Cfg 'AdServers' '';$ads=[string]$ads
 if(-not $ads){$ads=Ask "which AD domain(s) should be checked live? Separate several with ';'. Add AdServers to leaver-config.psd1 to skip this." 'AD domain(s)'}
 $list=@($ads -split ';'|ForEach-Object{$_.Trim()}|Where-Object{$_});if($list.Count -lt 1){Stop-Pre 'no AD domain given; live AD evidence is mandatory'}
 $p.AdServers=[string[]]$list
 foreach($k in @('ExclusionCsv','ApiTokenOwnersCsv')){$v=Get-Cfg $k '';$v=[string]$v;if($v){if(-not(Test-Path -LiteralPath $v -PathType Leaf)){Stop-Pre "$k file not found: $v"};$p[$k]=$v}}
 $sk=Get-Cfg 'SkipApiTokenCheck' $false;if([bool]$sk){$p.SkipApiTokenCheck=$true}
 $sd=Get-Cfg 'SoakDays' 3;$p.SoakDays=[int]$sd
}
$n=Ask 'at most how many accounts in this run? (start small for a pilot, e.g. 10)' 'Number'
$max=0;if(-not [int]::TryParse($n,[ref]$max) -or $max -lt 1 -or $max -gt 5000){Stop-Pre 'enter a number from 1 to 5000'}
$p.MaxAccounts=$max
$pl=Ask 'pilot list file? Full path of a CSV with an OktaUserId column, or just press Enter to take accounts in order.' 'Pilot list'
if($pl){if(-not(Test-Path -LiteralPath $pl -PathType Leaf)){Stop-Pre "pilot list not found: $pl"};$p.PilotListCsv=$pl}
$mode=Ask 'press Enter for a PLAN ONLY (nothing changes), or type CHANGE to make changes after the plan (you confirm again after seeing it).' 'Plan or CHANGE'
if($mode -ceq 'CHANGE'){$p.Execute=$true}elseif($mode){Stop-Pre "type CHANGE exactly (capitals) or press Enter; got '$mode'. Nothing started."}
Write-Host ''
Write-Host $(if($p.ContainsKey('Execute')){'Use an API token that is allowed to change users. The plan comes first, then the confirmation.'}else{'Plan only: a read-only token is enough.'}) -ForegroundColor Yellow
& $ScriptPath @p
````
