# 245 punctuation corrections

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/c1e403949fe393ea7a8c2af3dc2784fa5e08de9b/245_punctuation_corrections.task

## Scope
Corrects punctuation between various subfields in the 245 field.

## Steps
Remove double spaces
```
Replace all
(=245  .*\s)\s
$1
Search options: Use regular expressions
```

Remove period or semicolon before colon before $b
```
Replace all
(=245.*)[\.;]\s[:](\$b)
$1 :$2
Search options: Use regular expressions
```

Change $b to $c if there is a / before $b and $c starts with “by ”
```
Replace all
(^=245.*/)\$b([Bb]y\s)
$1$c$2
Search options: Use regular expressions
```

If punctuation is found after $b instead of before, move the punctuation to before $b
```
Replace all
(^=245.*[^\.:;=])(\$b)([\.:;=])\s
$1$3$2
Search options: Use regular expressions
```

Add punctuation before $b if missing
```
Replace all
(^=245.*[^\.:;=])(\$b)
$1:$2
Search options: Use regular expressions
```

Add space before punctuation before $b if missing
```
Replace all
(^=245.*\S)([:;=]\$b)
$1 $2
Search options: Use regular expressions
```

Delete space after $c
```
Replace all
(^=245.*\$c)\s
$1
Search options: Use regular expressions
```

Add slash before $c if missing
```
Replace all
(^=245.*[^/])(\$c)
$1/$2
Search options: Use regular expressions
```

Change : to / before $c
```
Replace all
(^=245.*):(\$c)
$1/$2
Search options: Use regular expressions
```

Add space before /$c if missing
```
Replace all
(^=245.*\S)(/\$c)
$1 $2
Search options: Use regular expressions
```

Remove the empty $c from the end
```
Replace all
(=245.*)(\s\/\$c$)
$1
Search options: Use regular expressions
```

Correct punctuation before $n
```
Replace all
(=245.*[^\.!]).+(\$n)
$1.$2
Search options: Use regular expressions
```

Correct punctuation before $p
```
Replace all
(^=245.*\$[abp].*[^\.])(\$p)
$1.$2
Search options: Use regular expressions

Replace all
(^=245.*\$n.*[^\.])(\$p)
$1,$2
Search options: Use regular expressions
```
