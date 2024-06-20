# 006_fixes_ebook_coding Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/50dec83fb00b151a34c989ec38bc38496405fc2e/006_fixes_ebook_coding.task

## Scope
Ensures that field 006 is coded correctly for eBooks.  Adds field 006 if missing.

## Steps
Ensure the following positions are set as follows:

00 (TypeCode): 		m	computer files

06 (FormItem): 		o	online

09 (FileType): 		d	document

```
Replace all
(=006  m).{4}(.).{5}(.).*
$1\\\\$2o\\d\$3\\\\\\
Search options: Use regular expressions
```

If missing, add: m\\\\\o\\d\\\\\\\\
```
Add/Delete field utility
Field: 006
Field data: m\\\\\o\\d\\\\\\\\
Add field options: Add field only if not present