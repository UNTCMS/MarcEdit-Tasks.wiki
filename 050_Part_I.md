# 050_Part_I Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/b65d7c33d2382e7725c8d2ff685d86c3bc533da7/050_Part_I.task

## Scope
Part I of III in a set of tasks for editing and selecting call numbers for e-resources. See part b below for instructions before part II.

## Special knowledge
You will need an OCLC API for Metadata and will need to set it up via OCLC API integration setting in MarcEdit

## Steps
Delete existing 090 fields

```
**Add/Delete Field Utility**
Field: 090
Accept all other settings
Click "Delete Field"
```

Copy all 050 fields to 090, delete source field.

```
**Copy field data**
Source Field: 050
Find in Field: [leave blank]
Destination Field: 090
Check "delete source field"
```
Swap 090 fields with subfields a and b back to 050

```
**Swap field utility**

Original Data: 
Field: 090
Indicators: [leave blank]
Subfields: ab
Find: $b

Modified Data: 
Field: 050
Indicators: [leave blank]
Subfields: ab
Find: [leave blank]
```

## 050 Part 1b
Generate Call numbers in MarcEdit
(Tools > Call Number Tools > Generate Call numbers)
```
Insert Instructions: 
Check "Add to all records"
Click "Choose classification"
```
```
Classifications: 
Check "Library of Congress"
Click "Choose subject options"
```
```
Uncheck the FAST options here
Click "Set Options"
```
```
Check "calculate cutters and dates" 
Cuttering Subfield: $b

Unselect "Append Flag to Date"

Unselect "Append Date Exceptions"

Check "use subfield z for matching"

"Insert if the following fields are not present": 050

"Insert generated classifications into the following field": 090 indicators \7 subfield a

