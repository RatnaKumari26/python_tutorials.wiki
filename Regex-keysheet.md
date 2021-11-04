- `.` Matches any single character except newline.
- `^` Starting of the string.
- `$` End of the string.
- `*` Matches zero and more reputations.
- `+` Matches one and more reputations.
- `?` Creates a named group.
- `{}` Matches specified number of repetitions.
- `\` Introduce a special character class.
- `[]` Specifies a character class, specifies a specific set of characters to match.
- `|` Creates a specialized group,Combaining arguments in the function call.
- `()` Creates a group.
- `:`,`#`,`=`,`!` Creates a specialized group.
- `<>` Creates a named group.
## re Module Function
### Regular Expessions in flags.
- re.I,M,S,X,A,U,L
### Searching Functions
- re.search()=>Search a string for a regex match.
- re.match()=>Looks for a regex match at the beginning of a string.
- re.fullmatch()=>Looks for a regex match on an entire string.
- re.findall()=>Returns a list of all regex matches in a string
- re.finditer()=>Returns an iterator that yields regex matches from a string
