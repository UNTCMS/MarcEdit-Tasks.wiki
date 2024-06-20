# 300_delete_digital Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/6d0cef66f0ed1e09aa32b272a458c62aefcad676/300_delete_digital.task

## Scope
Deletes "digital files" and "pdf file" from field 300.

## Steps
Remove "digital files"
```
Replace all
(=300.*)\s;\$cdigital files(.*)
$1$2
Search options: Use regular expressions
```

Remove "digital files"
```
Replace all
(=300.*),\sdigital files(.*)
$1$2
Search options: Use regular expressions
```

Remove "digital files"
```
Replace all
(=300.*)\s:\$bdigital files(.*)
$1$2
Search options: Use regular expressions
```

Delete “digital, PDF file” in $b
```
Replace all
(=300.*)\$a(.*)\s:\$b.*
$1$a1 online resource ($2)
Search options: Use regular expressions
```