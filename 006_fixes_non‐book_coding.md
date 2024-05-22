# 006 Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/94233bdda199eb550b6976d7ea8b137f710fb009/006_fixes_non-book_coding.task

## Scope
Deletes non-book 006 fields and replaces it with the standard book 006. Also deletes duplicate 006 fields.

## Steps
Add 'DELETE' to 006 field if it does not start with 'a'.
```
Replace all
(^=006  [^a].*)
$1DELETE
Search options: Check Use regular expression
```
Delete 006 fields with 'DELETE'
```
Add/Delete Field Utility
Field: 006
Field Data: DELETE
General options: Match case
Click Delete Field
```
Add generic 006 field for books
```
Add/Delete Field Utility
Field: 006
Field Data: a\\\\\\\\\\\\\\\\\
General options: Match case
Add Field Options: Insert Before
Click Add Field
```
Remove any duplicate 006 fields
```
Add/Delete Field Utility
Field: 006
General options: Match case
Delete field option: Remove Duplicate Data
Click Delete Field 
```