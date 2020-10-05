### Searching with regular expressions in Week 4 Lab

`[1-9]{1,3}\.` `[1-9]{1,3}\.` `[1-9]{1,3}\.` `[1-9]{1,3}\.` `0/ [0-9]{1,2} <- For each octet of an IP address and CIDR notation

Actual expression command appearance `egrep '[1-9]{1,3}\.[1-9]{1,3}\.[1-9]{1,3}\.[1-9]{1,3}\.0/[0-9]{1,2}' /tmp/examplefile`

[1-9] defines the character range (in this case 1-9). {1,3} defines the sequence length (in this case, between 1 and 3). The `\.` defines you are searching for a period (non-meta character).



***

### `.` Character

The `.` meta-character is used to represent a wildcard, so it will fit in for any character in the expression. For example, if you are searching a file for words with the letter "b" and any character after, you'd search for `'b.'` . If you want to find words with a "b" but ones that are more than two characters, you'd search `b..`, which would then remove any results with only one wildcard character that exists. To search for the actual character for a period (not a meta-character), you would need to do backslash followed by a period = `\.`


***

### Egrep

egrep (extended grep) is more useful for regex.

**RELEVANT OPTIONS** 

*  `-o, --only-matching` Prints only the matched (non-empty) parts of a matching line, with each such part on a separate output line.

* The `^` will search only for lines that start with what is searched. Should be inside the quotes*

* `-v` Performs an inverse search, will show all lines that DO NOT contain what is in quotes. *

***

**Helpful Organization Commands**

'| sort -u' Piping an egrep command into sort -u prints only the unique values.

`| tee file.txt` Pipes results into a text file (in this case, file.txt). -a when used with tee is used to append to a file as opposed to writing over the file.


***

### wget

wget retrieves the content of web pages. Example `wget https://examplewebsite.net/webpage`

-O can be used for setting an output file. Example `wget https://examplewebsite.net/webpage -O /tmp/webpage` 
