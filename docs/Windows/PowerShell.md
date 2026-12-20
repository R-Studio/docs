# PowerShell

## Snippets
### Get WLAN Strength
```powershell
while($true){Write-Host "Signal strength on $(date) was: $((netsh wlan show interfaces) -Match '^\s+Signal' -Replace '^\s+Signal\s+:\s+','')";Start-Sleep -Seconds 1}
```

With Colors:
```powershell
while($true) {
    $WLAN_INTERFACES=(netsh wlan show interfaces)
    $STRENGTH=(($WLAN_INTERFACES) -Match '^\s+Signal' -Replace '^\s+Signal\s+:\s+','')
    $MAC_ADDRESS=(($WLAN_INTERFACES) -Match '^\s+BSSID' -Replace '^\s+BSSID\s+:\s+','')
    
    if ($STRENGTH -lt 50) {
        Write-Host "Signal strength on $(date) was (AP-MAC: $MAC_ADDRESS): $STRENGTH" -Foregroundcolor Red
    } elseif ($STRENGTH -lt 80) {
        Write-Host "Signal strength on $(date) was (AP-MAC: $MAC_ADDRESS): $STRENGTH" -Foregroundcolor Yellow
    } else {
        Write-Host "Signal strength on $(date) was (AP-MAC: $MAC_ADDRESS): $STRENGTH" -Foregroundcolor Green
    }
    Start-Sleep -Seconds 1
}
```


### Active Directory (without PS Module)
#### Get Groups of the current User
```powershell
`(New-Object System.DirectoryServices.DirectorySearcher("(&(objectCategory=User)(samAccountName=$($env:username)))")).FindOne().GetDirectoryEntry().memberOf`
```
#### Get MemberOf a Group
```powershell
([System.DirectoryServices.DirectorySearcher]"(&(objectCategory=group)(name=<GROUP_NAME_TO_SEARCH>))").FindAll().Properties["Member"]
```


## Profile

```powershell
# Oh-my-POSH
Invoke-Expression (oh-my-posh init pwsh --config "C:\Users\rh31\OneDrive\Development\ohmyposh\robintheme.omp.json")

# General aliases
Set-Alias -Name ll -Value ls
Set-Alias -Name vi -Value vim
Set-Alias -Name c -Value cursor

# Kubernetes / Kubectl
Set-Alias -Name k -Value kubectl
Set-Alias -Name kc -Value kubectx
kubectl completion powershell | Out-String | Invoke-Expression
Register-ArgumentCompleter -CommandName k -ScriptBlock $__kubectlCompleterBlock

## Multiple Kubeconfigs to One (reads all config* in folder .kube and merges to .kube\config)
$env:KUBECONFIG="$((Get-ChildItem $HOME\.kube\ -Filter config*).fullname | Join-String -Separator ';')"
kubectl config view --merge --flatten > $HOME\.kube\config
$env:KUBECONFIG=""

# Add "which" function to find binary
function which ($command) {
    Get-Command -Name $command -ErrorAction SilentlyContinue |
        Select-Object -ExpandProperty Path -ErrorAction SilentlyContinue
}

## Fuzzy (inline file searcher)
if (Get-Command fzf -ErrorAction SilentlyContinue) {
    # Set default fzf options
    $env:FZF_DEFAULT_OPTS = '--height 40% --layout=reverse --border'
    
    # Set Ctrl+T to search for files
    Set-PSReadLineKeyHandler -Chord Ctrl+t -ScriptBlock {
        $line = $null
        $cursor = $null
        [Microsoft.PowerShell.PSConsoleReadLine]::GetBufferState([ref]$line, [ref]$cursor)
        
        # Extract the path before the cursor
        $pathBefore = $line.Substring(0, $cursor)
        $lastSpace = $pathBefore.LastIndexOf(' ')
        $partialPath = if ($lastSpace -ge 0) { $pathBefore.Substring($lastSpace + 1) } else { $pathBefore }
        
        # Determine the base directory to search in
        $searchDir = if ($partialPath -and (Test-Path -Path $partialPath -PathType Container)) {
            $partialPath
        } elseif ($partialPath) {
            $dir = Split-Path -Path $partialPath -Parent
            if ($dir -and (Test-Path -Path $dir -PathType Container)) { $dir } else { '.' }
        } else {
            '.'
        }
        
        # Change to the search directory and run fzf
        Push-Location $searchDir
        $result = fzf
        Pop-Location
        
        if ($result) {
            if ($searchDir -ne '.') {
                $prefix = if ($partialPath.EndsWith('/') -or $partialPath.EndsWith('\')) {
                    $partialPath
                } else {
                    if (Test-Path -Path $partialPath -PathType Container) {
                        "${partialPath}\"
                    } else {
                        $parentPath = Split-Path -Path $partialPath -Parent
                        if ($parentPath) { "${parentPath}\" } else { '' }
                    }
                }
                
                # Remove the existing partial path
                [Microsoft.PowerShell.PSConsoleReadLine]::Delete($cursor - $partialPath.Length, $partialPath.Length)
                
                # Insert the full path with the correct prefix
                [Microsoft.PowerShell.PSConsoleReadLine]::Insert($prefix + $result)
            } else {
                [Microsoft.PowerShell.PSConsoleReadLine]::Insert($result)
            }
        }
    }
}
```