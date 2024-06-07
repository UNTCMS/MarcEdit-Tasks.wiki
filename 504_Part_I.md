# 504_Part_I Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/9a90e149e2b6996bb7e0ad333a7e7fab03406dc6/504_Part_I.task

## Scope
Deletes duplicate 504 fields, moves 504 fields into the proper position, and codes position 024 of 008 fixed field if there are bibliographic references.

## Steps
Delete duplicate fields
```
Add/Delete field utility
Field: 504
Delete field options: Remove duplicate data
Delete field
```

Move up 504 field by swapping the field but not changing the data (i.e., swap 504 to 504)
```
Swap field utility
Original data: 
Field: 504
Modified data: 
Field: 504
```

Copy field 504 if contains bibliographical references to field 999
```
Copy field utility
Source field: 504
Find in field: bib
Destination field: 999
```

Standardize data in 999
```
Replace all
(=999.*\$a).*
$1bib
Search options: Use regular expressions
```

Remove duplicate data in field 999
```
Add/Delete field utility
Field: 999
Delete field options: Remove duplicate data
Delete field
```

Swap 999 $a to field 008, add to existing field
```
Swap field utility
Original data: 
Field: 999 $a
Modified data: 
Field: 008
Search options: Add to existing field
```

Correct coding
```
Replace all
(=008  .{24})b(\\.{14})$
$1\$2
Search options: Use regular expressions
```

Correct coding
```
Replace all
(=008  .{24})b([^\\])(\\.{13})$
$1$2\$3
Search options: Use regular expressions
```