# 245 Filing Indicator Corrections

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/8c942784597f2c216b6851f5ca74a8f4616c348e/245_filing_indicator_corrections.task

## Scope
Provides limited corrections to filing indicators for A, An, and The, as well as the usage of [ in $a.

## Steps
Set the correct filing indicator for A, An and The.
```
Replace all
(=245  .)[^2](\$a)(A\s)
${1}2${2}${3}
Search options: Use regular expressions

Replace all
(=245  .)[^3](\$a)(An\s)
${1}3${2}${3}
Search options: Use regular expressions

Replace all
(=245  .)[^4](\$a)(The\s)
${1}4${2}${3}
Search options: Use regular expressions
```
Set the correct filing indicator for [A, [An and [The.
```
Replace all
(=245  .)[^3](\$a)(\[A\s)
${1}3${2}${3}
Search options: Use regular expressions

Replace all
(=245  .)[^4](\$a)(\[An\s)
${1}4${2}${3}
Search options: Use regular expressions

Replace all
(=245  .)[^5](\$a)(\[The\s)
${1}5${2}${3}
Search options: Use regular expressions
```
Set the correct filing indicator for [A], [An] and [The].
```
Replace all
(=245  .)[^4](\$a)(\[A\]\s)
${1}4${2}${3}
Search options: Use regular expressions

Replace all
(=245  .)[^5](\$a)(\[An\]\s)
${1}5${2}${3}
Search options: Use regular expressions

Replace all
(=245  .)[^6](\$a)(\[The\]\s)
${1}6${2}${3}
Search options: Use regular expressions
```
Correct a filing indicator of 1 before an opening bracket ([) preceding a word that is not an article.
```
Replace all
(=245  .)[^0](\$a)(\[Thus\s)
${1}0${2}${3}
Search options: Use regular expressions

Replace all
(=245  .)[^0](\$a)(\[Tou\s)
${1}0${2}${3}
Search options: Use regular expressions
```

Correct a filing indicator of 1 before [ preceding a word that is not an article.
```
245 fields beginning with words starting with [B-[J

Replace all
(=245  .)[^0](\$a)(\[[B-J])
${1}0${2}${3}
Search options: Use regular expressions

245 fields beginning with words starting with [M-[R

Replace all
(=245  .)[^0](\$a)(\[[M-R])
${1}0${2}${3}
Search options: Use regular expressions

245 fields beginning with words starting with [V-[W

Replace all
(=245  .)[^0](\$a)(\[[V-W])
${1}0${2}${3}
Search options: Use regular expressions
```
Correct filing indicators for 245 fields that have a bracketed word following an initial article.
```
Replace all
(=245  .)[^3](\$a)(A\s\[)
${1}3${2}${3}
Search options: Use regular expressions

Replace all
(=245  .)[^4](\$a)(An\s\[)
${1}4${2}${3}
Search options: Use regular expressions

Replace all
(=245  .)[^5](\$a)(The\s\[)
${1}5${2}${3}
Search options: Use regular expressions
```