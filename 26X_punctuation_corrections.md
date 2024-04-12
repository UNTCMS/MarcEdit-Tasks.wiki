# 26X_punctuation_corrections

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/73a70ae48652afcbb9059c29f90b399155057481/26X_punctuation_corrections.task

## Scope
Corrects incorrect punctuation and spacing in the publication statement

## Steps
Replace comma before second $a with a semicolon
```
Replace all
(=26[04]\s{2}.+?\$a.*),\s(\$a)
$1 ;$2
Search options: Use regular expressions

Replace all
(=26[04]\s{2}.+?\$a.*),(\$a)
$1;$2
Search options: Use regular expressions
```

Replace colon before $a with semicolon
```
Replace all
(^=26[04]\s{2}.+?\$a.*\s):(\$a)
$1;$2
Search options: Use regular expressions

Replace all
(^=26[04]\s{2}.+?\$a.*):(\$a)
$1;$2
Search options: Use regular expressions
```

Add semicolon before second $a if missing
```
Replace all
(^=26[04]\s{2}.+?\$a.*[^;])(\$a)
$1;$2
Search options: Use regular expressions
```

Add space before semicolon if missing
```
Replace all
(=26[04]\s{2}.+?\$a.*\S)(;\$a)
$1 $2
Search options: Use regular expressions
```

Replace semicolon before $b with colon
```
Replace all
(^=26[04]\s{2}.+?\$a.*\s);(\$b)
$1:$2
Search options: Use regular expressions
```

Add colon before $b if missing
```
Replace all
(^=26[04]\s{2}.+?\$a.*[^:=])(\$b)
$1:$2
Search options: Use regular expressions
```

Add space before colon before $b if missing
```
Replace all
(^=26[04]\s{2}.+?\$a.*\S)([:=]\$b)
$1 $2
Search options: Use regular expressions
```

Add copyright symbol before date in 264 \4$c
```
Replace all
(=264  .4\$c)(\d)
$1{copy}$2
Search options: Use regular expressions
```

Add comma before $c if missing
```
Replace all
(^=26[04]\s{2}.[0123\\].*) .?(\$c)
$1$2
Search options: Use regular expressions

Replace all
(^=26[04]\s{2}.[0123\\].+?\b)[^,](\$c)
$1,$2
Search options: Use regular expressions

Replace all
(^=260\s{2}.+?[^,])(\$c)
$1,$2
Search options: Use regular expressions

Replace all
(^=264\s{2}.1.*[^,])(\$c)
$1,$2
Search options: Use regular expressions
```

Delete the space before a comma
```
Replace all
(^=26[04]\s{2}.*)\s(,\$c)
$1$2
Search options: Use regular expressions
```

Delete terminal period at the end of the field if the last subfield ends with an ellipsis, exclamation point, hyphen, period (following an abbreviation or initial), question mark, closing bracket, or closing parenthesis
```
Replace all
(^=26.*[\.!-\?\]\)])\.$
$1
Search options: Use regular expressions
```

Add terminal period if missing
```
Replace all
(^=260\s{2}.*[^\.\]\>\-\)])$
$1.
Search options: Use regular expressions

Replace all
(^=264\s{2}.1.*[^\.\]\>\-\)]$)
$1.
Search options: Use regular expressions
```

Delete period after copyright date
```
Replace all
(^=264\s{2}.4.*)\.$
$1
Search options: Use regular expressions
```