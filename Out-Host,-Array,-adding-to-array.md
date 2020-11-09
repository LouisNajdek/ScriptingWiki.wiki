Out-Host - prints to console

Array initialize - `$arrLog = a()`     - $arrLog = variable array is being initiliazed as

Add to array 

`foreach ($tempLog in $theLogs) {`

    `# Add each log to the array`
    `# NOTE: These are stored in the array as a hashtable in the format:`
    `# @{Log=LOGNAME]`
    `$arrLog += $tempLog`

   ` }`

View array index - `$arrLog[0]`