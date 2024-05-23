# 050_Part_III

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/9413d63e24bd5c6884f320eba3462d97d68d90bc/050_Part_III.task

## Scope
Formats Cutters, puts all call numbers in field 050, adds the suffix "eb" to call numbers.

## Pre-run step
Generate Cutter numbers to remaining call numbers in 090

## Steps
If first Cutter number is in $b, add a period
```
Replace all
(=090.*\$a[A-Z]*[\d\.]*\$b)([A-Z])
$1.$2
Search options: Use Regular Expressions 
```
Swap 090 subfields ab if $b present to 050 \4 subfields ab
```
Swap field utility
Original data: 
Field: 090$ab if has $b
Modified data: 
Field: 050 \4 $ab
```
Swap 050 subfield a if $b present to 090 subfield z
```
Swap field utility
Original data: 
Field: 050$a if has $b
Modified data: 
Field: 090$z
Copy source and add to existing field
```
Delete 090 with $z
```
Delete field
Field: 090
Field data: $z
```
Delete second $a in 050
```
Replace all
(=050.*\$a.*)\$a.*
$1
Search options: Use Regular Expressions
```
Append eb to the end of the call number
```
Edit subfield utility
Field: 050
Subfield: b
Field data: ^e
Replace with: eb
```
Replace ebeb with eb
```
Edit subfield utility
Field: 050
Subfield: b
Field data: ebeb
Replace with: eb
```