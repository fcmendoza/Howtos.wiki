http://regexr.com/

```
\d{2,5}\s[a-zA-Z]+\s[a-zA-Z]+[,\s]+[a-zA-Z]+[,\s]+\d+[,\s]+[a-zA-Z]+[,\s]+[a-zA-Z]+[,\s]+\d{5}
```

```
\d{2,5}\s[a-zA-Z]+\s[a-zA-Z]+[,\s]+([a-zA-Z]+\s+\d+)?[,\s]+[a-zA-Z]+[,\s]+[a-zA-Z]+[,\s]+\d{5}
```

`[,\s]+` comma and/or space one or more times

## Operators

`*` 0 or more of the preceding expression

`+` 1 or more of the preceding expression