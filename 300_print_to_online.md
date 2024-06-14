# 300_print_to_online Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/41f5dde246b978c585de9ee09ad036f639079ab0/300_print_to_online.task

## Scope
Changes the 300 field from print book to eBook.

## Steps
Copy 300 to 999, delete source field
```
Copy field data
Source field: 300
Destination field: 999
Options: Delete source field
```

Swap 999 subfields ab if contains 1 online resource to 300 subfields ab
```
Swap field utility 
Field: 999
Subfields: ab
Find: 1 online resource 
Field: 300
Subfields: ab
```

Remove $c
```
Replace all
(=999.*)\s;\$c.*
$1
Search options: Use regular expressions
```

Add 1 online resource if $b is present
```
Replace all
(=999.*\$a)(.*)(\s:\$b.*)
${1}1 online resource (${2})${3}
Search options: Use regular expressions
```

Swap 999 subfields ab if contains 1 online resource to 300 subfields ab
```
Swap field utility 
Field: 999
Subfields: ab
Find: 1 online resource 
Field: 300
Subfields: ab
```

Add 1 online resource
```
Replace all
(=999.*\$a)(.*)
${1}1 online resource (${2})
Search options: Use regular expressions
```

Swap 999 subfield a if contains 1 online resource to 300 subfields a
```
Swap field utility 
Field: 999
Subfields: ab
Find: 1 online resource 
Field: 300
Subfields: ab
```
