Out-Host - prints to console

Array initialize - `$arrLog = a()`     - $arrLog = variable array is being initiliazed as

# Add to array 

`foreach ($tempLog in $theLogs) {`

    `# Add each log to the array`
    `# NOTE: These are stored in the array as a hashtable in the format:`
    `# @{Log=LOGNAME]`
    `$arrLog += $tempLog`

   ` }`

View array index - `$arrLog[0]`

# Check if the user wants to quit
    if ($readLog -match "^[qQ]$") {

        # Stop executing and close
        break

    }

`^` = Start at beginning of line, `[qQ]` checks for lower and uppercase Q, `$` means another life. 


# Concatenating Variables + Strings to proper format

$theLog = "^@{Log=" + $logToSearch + "}$"

### Pass parameter

Format = `function youre sending parameter` `-NameOfParameter` `Value`

Example: 

`newFunction -newParameter $ValueofParameter`

` Param([string]$logToSearch)` - Adds to _global_ scope