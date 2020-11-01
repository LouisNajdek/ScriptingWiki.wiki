Get-Process | Select-Object ProcessName, Path, ID | Export-Csv -Path `
Export-Csv -Path "C:\users\Louis\Desktop\myProcesses.csv"  -NoTypeInformation

`$_.` - Denotes properties - Example: `Get-Service | Where { $_.Status -eq "Running" }`

`ps | where { $_.ProcessName -eq "Discord" } | select ProcessName, ID, Path` - `ps` = Alias of Get-Process

`Update-Help`

`Get-Help Start-Process -examples`
