# 26x_Publication_Copyright Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/f6de59e9b729f563a84bace35e9670b07eff4a5a/26x_Publication_Copyright.task

## Scope
Correct dates in 008 to match publication dates and copyright dates in 260/264.

## Steps
Add the date of publication, distribution, etc. in field 260 to field 999.
```
Swap field utility
Original data: 
Field: 260 $c
Modified data: 
Field: 999 \\ $c
Copy source 
```

Add the date of publication in field 264 to field 999.
```
Swap field utility
Original data: 
Field: 264 \1 $c
Modified data: 
Field: 999 \1 $c
Copy source
```

Add the date of distribution in field 264 to field 999.
```
Swap field utility
Original data:  
Field: 264 \2 $c
Modified data: 
Field: 999 \1 $d
Add to existing field/create new
```

Delete 999 $d if 999 has $c.
```
Replace all
(=999.*\$c.*)\$d.*
$1
Search options: Use Regular Expressions
```

Format 999 as single date.
```
Replace all
(=999.*)\$[cd].*(\d{4}).*
$1$cs$2\\\\
Search options: Use Regular Expressions
```

Add the copyright notice date in field 264 to field 999.
```
Swap field utility
Original data: 
Field: 264 \4 $c 
Modified data: 
Field: 999 $d
Copy source and add to existing field
```

Format 999 for copyright date.
```
Replace all
(=999.*\$c)s(\d{4}).*(\d{4})
$1t$2$3
Search options: Use Regular Expressions
```

Add the 999 data to the fixed-length data elements.
```
Swap field utility
Original data: 
Field: 999 $c
Modified data: 
Field: 008
Add to existing field
```

Correct dates in 008.
```
Replace all
(=008  .{6}).{9}(.{25})(.*)
$1$3$2
Search options: Use Regular Expressions

