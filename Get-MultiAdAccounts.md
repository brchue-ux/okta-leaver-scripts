# Get-MultiAdAccounts.ps1: Multi-AD account lister (read-only copy for review)

This is a text copy for reading and review only. **Do not run it, and do not rebuild a script from it.**
Run only the real `Get-MultiAdAccounts.ps1`, installed with the update command. Its fingerprint must be:

`F7628B4AE8748F8FD5252D262A8E70983DB0984D09E020AA3BD51321AACA7563`

````powershell
# Get-MultiAdAccounts | Windows PowerShell 5.1 | READ-ONLY: Get-ADUser lookups only, nothing in AD or Okta is changed
#
# For the leavers whose employee ID matched more than one AD account in the latest reconciliation run, list every
# AD account carrying that ID and show whether they look like one person's accounts (e.g. jsmith + adm.jsmith).
#
# Usage (in the same PowerShell window as the other scripts):
#   & C:\Temp\7.2\Get-MultiAdAccounts.ps1                               (current domain)
#   & C:\Temp\7.2\Get-MultiAdAccounts.ps1 -Server corp.example,dc2.other.example   (several domains)
#
# Needs the ActiveDirectory module (RSAT) and normal read access to user objects.
# Writes, in the run folder (identifiers; keep it there):
#   multi-ad-accounts.csv   one row per AD account found
#   multi-ad-employees.csv  one row per employee ID with the pattern and state (v1.7+ uses it as AD evidence)
# Patterns treated as one person by v1.7: SAME_NAME_IN_SEVERAL_DOMAINS, SAME_PERSON_ADMIN_OR_SECONDARY,
#  EMPLOYEE_NUMBER_ACCOUNT_PLUS_ONE (one account named after the employee number plus exactly one other),
#  SAME_PERSON_SIMILAR_NAMES (all names share a 4-letter piece), ONLY_ONE_ACCOUNT_NOW.
# Never: DIFFERENT_NAMES, NOT_FOUND_NOW, PLACEHOLDER_ID_SUSPECTED (more than 5 accounts on one ID).
# Prints counts only (no identifiers), so the screen output is safe to share.
[CmdletBinding()]
param([string]$RunFolder='',[string]$OutputRoot='',[string[]]$Server=@(),[string]$EmployeeIdAttribute='employeeID')
$ErrorActionPreference='Stop';Set-StrictMode -Version 2

if(-not $RunFolder){
 if(-not $OutputRoot){$OutputRoot=Join-Path $env:USERPROFILE 'OktaLeaverReconcile'}
 $last=@(Get-ChildItem -LiteralPath $OutputRoot -Directory -Filter 'run-*'|Sort-Object Name -Descending)|Select-Object -First 1
 if($null -eq $last){Write-Host "No run folders under $OutputRoot";exit 1}
 $RunFolder=$last.FullName
}
$rowsPath=Join-Path $RunFolder 'all-rows.csv'
if(-not(Test-Path -LiteralPath $rowsPath)){Write-Host "Run is not finished: all-rows.csv missing in $RunFolder";exit 1}
$ids=@(Import-Csv -LiteralPath $rowsPath|Where-Object{$_.ADState -like 'MULTIPLE_AD*' -and $_.EmployeeId}|Select-Object -ExpandProperty EmployeeId -Unique)
Write-Host ("Run folder: {0}" -f (Split-Path -Leaf $RunFolder))
Write-Host ("Employee IDs with more than one AD account in that run: {0}" -f $ids.Count)
if($ids.Count -eq 0){exit 0}

if(-not (Get-Command Get-ADUser -ErrorAction SilentlyContinue)){
 try{Import-Module ActiveDirectory -ErrorAction Stop}catch{Write-Host 'STOP: the ActiveDirectory PowerShell module is not available on this PC (RSAT). Run this where Get-ADUser works.';exit 1}
}
$targets=@($Server|Where-Object{$_})
if($targets.Count -eq 0){$targets=@('');Write-Host 'Searching the current domain only. Use -Server domain1,domain2 to include other domains.'}
else{Write-Host ("Searching: {0}" -f ($targets -join ', '))}

$props=@($EmployeeIdAttribute,'Enabled','SamAccountName','UserPrincipalName','DistinguishedName','whenCreated','lastLogonTimestamp','ObjectGUID')
$accounts=New-Object 'System.Collections.Generic.List[object]';$failed=New-Object 'System.Collections.Generic.List[string]';$failedIds=@{};$lookupUtc=[DateTime]::UtcNow.ToString('o')
$n=0
foreach($id in $ids){
 $n++;if(($n % 25) -eq 0 -or $n -eq $ids.Count){Write-Host ("[{0}] looked up {1} of {2}" -f (Get-Date).ToString('HH:mm:ss'),$n,$ids.Count)}
 $f="$EmployeeIdAttribute -eq '"+($id -replace "'","''")+"'"
 foreach($s in $targets){
  try{
   $a=@{Filter=$f;Properties=$props};if($s){$a.Server=$s}
   foreach($u in @(Get-ADUser @a)){
    if($null -eq $u){continue}
    $ll='';$llv=$u.lastLogonTimestamp;if($llv){$ll=[DateTime]::FromFileTimeUtc([long]$llv).ToString('yyyy-MM-dd')}
    $wc='';if($u.whenCreated){$wcd=$u.whenCreated;$wc=$wcd.ToString('yyyy-MM-dd')}
    $accounts.Add([pscustomobject][ordered]@{EmployeeId=$id;Server=$s;SamAccountName=[string]$u.SamAccountName;UserPrincipalName=[string]$u.UserPrincipalName;Enabled=[string]$u.Enabled;DistinguishedName=[string]$u.DistinguishedName;WhenCreated=$wc;LastLogonApprox=$ll;ObjectGUID=[string]$u.ObjectGUID})
   }
  }catch{$failed.Add($s);$failedIds[$id]=$true}
 }
}

# Pattern per employee: strip common admin/secondary markers and compare the remaining names.
$marker='^(?:adm|admin|a|sa|da|ea|x|ad|priv|su|t0|t1|t2)[._-]+|[._-]+(?:adm|admin|a|sa|da|ea|x|ad|priv|su|t0|t1|t2)$'
$emp=New-Object 'System.Collections.Generic.List[object]'
foreach($id in $ids){
 $mine=@($accounts|Where-Object{$_.EmployeeId -ceq $id})
 $sams=@($mine|ForEach-Object{$_.SamAccountName.ToLowerInvariant()})
 $bases=@($sams|ForEach-Object{$_ -replace $marker,''}|Sort-Object -Unique)
 $marked=@($sams|Where-Object{$_ -match $marker}).Count
 $idl=$id.ToLowerInvariant();$others=@($sams|Where-Object{$_ -ne $idl})
 $similar=$false;if($sams.Count -gt 1){$f0=$sams[0];$similar=$true;foreach($o in $sams){$hit=$false;for($k=0;$k -le $f0.Length-4;$k++){if($o.Contains($f0.Substring($k,4))){$hit=$true;break}};if(-not $hit){$similar=$false}}}
 $pattern=$(
  if($mine.Count -gt 5){'PLACEHOLDER_ID_SUSPECTED'}
  elseif($mine.Count -eq 0){'NOT_FOUND_NOW'}
  elseif($mine.Count -eq 1){'ONLY_ONE_ACCOUNT_NOW'}
  elseif(@($sams|Sort-Object -Unique).Count -eq 1){'SAME_NAME_IN_SEVERAL_DOMAINS'}
  elseif($bases.Count -eq 1 -and $marked -gt 0){'SAME_PERSON_ADMIN_OR_SECONDARY'}
  elseif($sams -contains $idl -and $others.Count -eq 1){'EMPLOYEE_NUMBER_ACCOUNT_PLUS_ONE'}
  elseif($similar){'SAME_PERSON_SIMILAR_NAMES'}
  else{'DIFFERENT_NAMES'})
 $en=@($mine|Where-Object{$_.Enabled -eq 'True'}).Count
 $state=$(if($mine.Count -eq 0){'-'}elseif($en -eq 0){'ALL_DISABLED'}elseif($en -eq $mine.Count){'ALL_ENABLED'}else{'SOME_ENABLED'})
 $emp.Add([pscustomobject][ordered]@{EmployeeId=$id;AccountsFound=$mine.Count;Pattern=$pattern;State=$state;EnabledCount=$en;LookupComplete=$(if($failedIds.ContainsKey($id)){'NO'}else{'YES'});LookupUtc=$lookupUtc;LookupServers=(@($targets|ForEach-Object{if($_){$_}else{'(current domain)'}}) -join ';');SamAccountNames=($sams -join ';')})
}
$accounts|Export-Csv -LiteralPath (Join-Path $RunFolder 'multi-ad-accounts.csv') -NoTypeInformation -Encoding UTF8
$emp|Export-Csv -LiteralPath (Join-Path $RunFolder 'multi-ad-employees.csv') -NoTypeInformation -Encoding UTF8

Write-Host ''
Write-Host ("AD accounts found: {0} for {1} employee IDs" -f $accounts.Count,$ids.Count)
if($failed.Count -gt 0){Write-Host ("WARNING: {0} lookups failed (servers: {1}); those results are incomplete" -f $failed.Count,(@($failed|Sort-Object -Unique) -join ', ')) -ForegroundColor Yellow}
Write-Host 'Pattern x state (employee IDs):'
foreach($g in @($emp|Group-Object Pattern,State|Sort-Object Count -Descending)){Write-Host ("  {0,-34} {1,-14} {2,5}" -f $g.Group[0].Pattern,$g.Group[0].State,$g.Count)}
$mk=@($accounts|ForEach-Object{$s0=$_.SamAccountName.ToLowerInvariant();if($s0 -match '^((?:adm|admin|a|sa|da|ea|x|ad|priv|su|t0|t1|t2)[._-]+)'){$Matches[1]+'*'}elseif($s0 -match '([._-]+(?:adm|admin|a|sa|da|ea|x|ad|priv|su|t0|t1|t2))$'){'*'+$Matches[1]}})
if($mk.Count -gt 0){Write-Host 'Name markers seen:';foreach($g in @($mk|Group-Object|Sort-Object Count -Descending)){Write-Host ("  {0,-12} {1,5}" -f $g.Name,$g.Count)}}
Write-Host ''
Write-Host "Details (with names) are in multi-ad-employees.csv and multi-ad-accounts.csv in the run folder. Nothing was changed."
````
