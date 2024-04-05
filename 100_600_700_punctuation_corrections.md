# 100_600_700 punctuation corrections

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/0fe24f3feafdbad0fabed3f81df5fbf1daaafb96/100_600_700_punctuation_corrections.task

## Scope
Deletes unnecessary spaces, corrects punctuation before $d and $e, and deletes commas before $q and $c in 100, 600, and 700 fields. You will need to adapt the find queries if you have 110, 610, or 710 fields that need editing; change =[167]00 to =[167]10 or =[167][01]0 to find all X00 and X10 fields.

## Steps
Delete space after $a (not limited to X00 fields)
```
Replace all
(=[167].{8})\s(.*)
$1$2
Search options: Use regular expressions
```

Add comma before $d if missing.
```
Replace all
(=[167]00.*[^,])(\$d)
$1,$2
Search options: Use regular expressions
```

Add comma after a date before $e.
```
Replace all
(=[167]00.*\d)(\$e)
$1,$2
Search options: Use regular expressions
```

If $e is preceded by a digit and a period, the period should be replaced with a comma.
```
Replace all
(=[167]00.*\d)\.(\$e)
$1,$2
Search options: Use regular expressions
```

If there isn't already a comma or dash before the $e, add one.
```
Replace all
(=[167]00.*[^,-])(\$e.*)
$1,$2
Search options: Use regular expressions
```

Delete extra space before $e.
```
Replace all
(=[167]00.*) (,\$e.*)
$1$2
Search options: Use regular expressions
```

Change a period before $e to a comma if there are two letters before the period.
```
Replace all
(=[167]00.*\w\w)\.(\$e)
$1,$2
Search options: Use regular expressions
```

Add a comma after a question mark before $e.
```
Replace all
(=[167]00.*\?)(\$e)
$1,$2
Search options: Use regular expressions
```

Delete comma before $q.
```
Replace all
(=[167]00.*),(\$q.*)
$1$2
Search options: Use regular expressions
```

Delete comma before $c.
```
Replace all
(=[167]00.*),(\$c\(.*)
$1$2
Search options: Use regular expressions
```

Add period at the end if missing and there is no $4.
```
Replace all
(=[17][01]0.*\$[^4][^\$]*[^\)-\.]$)
$1.
Search options: Use regular expressions
```