### `.` Character

The `.` meta-character is used to represent a wildcard, so it will fit in for any character in the expression. For example, if you are searching a file for words with the letter "b" and any character after, you'd search for `'b.'` . If you want to find words with a "b" but ones that are more than two characters, you'd search `b..`, which would then remove any results with only one wildcard character that exists. To search for the actual character for a period (not a meta-character), you would need to do backslash followed by a period = `\.`

