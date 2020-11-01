Get-Process | Select-Object ProcessName, Path, ID | Export-Csv -Path `
Export-Csv -Path "C:\users\Louis\Desktop\myProcesses.csv"  -NoTypeInformation