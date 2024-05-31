# 245_Electronic_Resource_Removal Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/fb0a40913d4c36386d8713933b207f604dca0260/245_Electronic_Resource_Removal.task

## Scope
Removes $h electronic resource from field 245.

## Steps
Put 245 $h into a separate group from the rest of the field, then remove it.
```
Replace all
(=245.*)\$h\[electronic resource\]
$1
Search options: Use Regular Expressions 
```