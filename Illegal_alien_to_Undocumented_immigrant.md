# Illegal_alien_to_Undocumented_immigrant Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/22ee5094a1d9700bdd12beafd5a50385d3336803/Illegal_alien_to_Undocumented_immigrant.task

## Scope
Changes "illegal alien" to "undocumented immigrant" in subject headings

## Special knowledge
For this task, it is necessary to know how to create loops.

## Steps
Copy "Illegal alien" from 650 to 692
```
Copy field data
Source field: 650
Find in field: Illegal alien
Destination field: 692
```

Copy "illegal alien" from 650 to 692
```
Copy field data
Source field: 650
Find in field: illegal alien
Destination field: 692
```

Edit indicators
```
Edit indicator utilities 
Field: 650
Indicators: **
Field data: Illegal alien
Replace with indicators: \7 
```

Edit indicators
```
Edit indicator utilities 
Field: 650
Indicators: **
Field data: illegal alien
Replace with indicators: \7 
```

Format 650 fields with "illegal alien" or "Illegal alien"
```
Replace all
#STARTLOOP:r=0
Find: (=650.*[Ii]llegal alien.*)\$[012][^\$]*
Replace: $1
Search options: Use regular expressions
#ENDLOOP
```

Add a local heading designation to 650s with "illegal alien" or "Illegal alien"
```
Replace all
(=650.*[Ii]llegal alien.*)
${1}$2local
Search options: Use regular expressions
```

Replace "Illegal alien" with "Undocumented immigrant"
```
Replace all
(=650.*)Illegal alien
$1Undocumented immigrant
Search options: Use regular expressions
```

Replace "illegal alien" with "Undocumented immigrant"
```
Replace all
(=650.*)illegal alien
$1Undocumented immigrant
Search options: Use regular expressions
```

Delete duplicate 650s
```
Add/delete field utility
Field: 650
Delete field options: Remove duplicate data
```