# 007 Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/9413d63e24bd5c6884f320eba3462d97d68d90bc/007_fixes_ebook_coding.task

## Scope
Correct 007 coding for e-resources.

## Steps
If 007 field starts with 'c', corrects coding at positions 01, 02, and 04.
```
Replace all
(=007  c)..(.).(.{9}).*
$1r\$2n$3
Search options: Check Use regular expressions
```
Replace slash (\) with pipe (|) as appropriate.
```
Replace all
=007  cr\\n\|||\\\\\
=007  cr\|n|||||||||
Search options: Match case
```
Deletes duplicate 007 fields
```
Add/Delete Field Utility
Field: 007
Delete Field Options: Check Remove Duplicate Data
Click Delete Field
```
Adds a basic 007 field if none are present
```
Add/Delete Field Utility
Field: 007
Field Data: cr\|n|||||||||
Add Field Options: Check Add field only if not present
Click Add Field
```