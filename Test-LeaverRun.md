# Test-LeaverRun.ps1: Run self-check (read-only copy for review)

This is a text copy for reading and review only. **Do not run it, and do not rebuild a script from it.**
Run only the real `Test-LeaverRun.ps1`, installed with the update command. Its fingerprint must be:

`D93052F2EBF77B002692ACC4711E4524416473D10CAD4BBD9E6840202BFB9F2B`

````powershell
# Test-LeaverRun | Windows PowerShell 5.1 | READ-ONLY self-check of a finished reconciliation run folder
#
# Usage:  powershell -ExecutionPolicy Bypass -File .\Test-LeaverRun.ps1            (latest run folder)
#         powershell -ExecutionPolicy Bypass -File .\Test-LeaverRun.ps1 -RunFolder <path>
#
# Reads only local files in the run folder. No network, no token, nothing written.
# Prints counts only (no identifiers), so its output is safe to share. Ends with ALL CHECKS PASSED or N CHECK(S) FAILED.
[CmdletBinding()]
param([string]$RunFolder='',[string]$OutputRoot='')
$ErrorActionPreference='Stop';Set-StrictMode -Version 2
if(-not $RunFolder){
 if(-not $OutputRoot){$OutputRoot=Join-Path $env:USERPROFILE 'OktaLeaverReconcile'}
 $last=@(Get-ChildItem -LiteralPath $OutputRoot -Directory -Filter 'run-*'|Sort-Object Name -Descending)|Select-Object -First 1
 if($null -eq $last){Write-Host "No run folders under $OutputRoot";exit 1}
 $RunFolder=$last.FullName
}
foreach($f in @('all-rows.csv','clearance-manifest.csv','summary.json')){if(-not(Test-Path -LiteralPath (Join-Path $RunFolder $f))){Write-Host "Run is not finished: $f missing in $RunFolder";exit 1}}
$rows=@(Import-Csv -LiteralPath (Join-Path $RunFolder 'all-rows.csv'))
$man=@(Import-Csv -LiteralPath (Join-Path $RunFolder 'clearance-manifest.csv'))
$sum=Get-Content -LiteralPath (Join-Path $RunFolder 'summary.json') -Raw|ConvertFrom-Json
$script:fails=0
function Check([string]$Name,[int]$Bad){if($Bad -eq 0){Write-Host "PASS  $Name"}else{Write-Host "FAIL  $Name ($Bad rows)" -ForegroundColor Red;$script:fails++}}
$idRe='^00u[A-Za-z0-9]{17}$'
$yes=@($rows|Where-Object{$_.WouldClear -eq 'YES'})

Write-Host ("Run folder checked: {0}" -f (Split-Path -Leaf $RunFolder))
Write-Host ("Script version {0} | rows {1} | date checked {2}" -f $sum.Version,$rows.Count,$sum.TerminationDates.DateCheckedOn)
Write-Host ''
Check 'every source row is in the output' ([Math]::Abs($rows.Count-[int]$sum.Source.Rows))
Check 'no row is authorized for execution (ExecutionEligible=NO)' (@($rows|Where-Object{$_.ExecutionEligible -ne 'NO'}).Count)
Check 'manifest matches the cleared rows' ([Math]::Abs($man.Count-$yes.Count))
Check 'cleared: termination date passed' (@($yes|Where-Object{$_.TerminationDateCheck -ne 'PASSED' -or -not $_.TerminationDay -or $_.TerminationDay -ge $_.DateCheckedOn}).Count)
Check 'cleared: AD verified disabled' (@($yes|Where-Object{$_.ADState -ne 'DISABLED'}).Count)
Check 'cleared: exactly one Okta match, confirmed live' (@($yes|Where-Object{$_.OktaMatchCount -ne '1' -or $_.IdentityStatus -ne 'MATCH' -or $_.StatusSource -ne 'LIVE' -or -not $_.LiveReadUtc}).Count)
Check 'cleared: full 20-character Okta user ID' (@($yes|Where-Object{$_.OktaUserId -cnotmatch $idRe}).Count)
Check 'cleared: not already deprovisioned' (@($yes|Where-Object{$_.OktaStatus -eq 'DEPROVISIONED'}).Count)
Check 'cleared: no hold reasons' (@($yes|Where-Object{$_.HoldReasons}).Count)
Check 'cleared: clearance path is AD_DISABLED' (@($yes|Where-Object{$_.ClearancePath -ne 'AD_DISABLED'}).Count)
$dupU=@($yes|Group-Object OktaUserId|Where-Object{$_.Count -gt 1}).Count
Check 'cleared: no Okta user ID appears twice' $dupU
$dupE=@($yes|Group-Object EmployeeId|Where-Object{$_.Count -gt 1}).Count
Check 'cleared: no employee ID appears twice' $dupE
Check 'not-yet-terminated rows never clear' (@($rows|Where-Object{$_.ClearancePath -eq 'EXCLUDED_FUTURE_TERMINATION' -and ($_.WouldClear -ne 'NO' -or ($_.TerminationDay -and $_.TerminationDay -lt $_.DateCheckedOn))}).Count)
Check 'missing or invalid dates never clear' (@($rows|Where-Object{($_.TerminationDateCheck -eq 'MISSING' -or $_.TerminationDateCheck -eq 'INVALID') -and $_.WouldClear -ne 'NO'}).Count)
Check 'every held row has a reason' (@($rows|Where-Object{$_.ClearancePath -eq 'HOLD' -and -not $_.HoldReasons}).Count)

Write-Host ''
$paths=@($rows|Group-Object ClearancePath|Sort-Object Count -Descending)
Write-Host 'Final states:'
foreach($g in $paths){Write-Host ("  {0,-30} {1,6}" -f $g.Name,$g.Count)}
$final=@($rows|Where-Object{$_.ClearancePath -ne 'HOLD'}).Count
Write-Host ("  reached a final state: {0} of {1} ({2:P1})" -f $final,$rows.Count,($final/[Math]::Max(1,$rows.Count)))
Write-Host ("  Okta users with no employeeNumber (residual risk for NO_OKTA_ACCOUNT): {0}" -f $sum.OktaIndex.WithoutEmployeeNumber)
Write-Host ''
if($script:fails -eq 0){Write-Host 'ALL CHECKS PASSED' -ForegroundColor Green;exit 0}
Write-Host ("{0} CHECK(S) FAILED - do not use this manifest; bring the failing check names back" -f $script:fails) -ForegroundColor Red;exit 1
````
