# 001 Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/157ce96e930dd67769f6a6e4414cdbaccc0a43c8/001_delete_prefix_leading_zeros_ending_slash.task

## Scope
Deletes all leading prefixes and zeros. Also deletes all slash marks at the end.

## Steps
```
Replace all
Find: (=001  )[a-z]*0*(.*)
Replace: $1$2
Search options: Check "Use regular expressions"
```
```
Replace all
Find: (=001.*)\\
Replace: $1
Search options: Check "Use regular expressions"
```

