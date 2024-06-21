# 33x_streaming_video Edits

## Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/blob/68a0b6dafb24108c256b7ba4e5d934f21ec9b532/33x_streaming_video.task

## Scope
Corrects field 336 for streaming video.  Adds field 336 if needed.  Deletes all fields 337 and 338, adds correctly formatted versions for streaming video.

## Steps
Add $b to field 336 if missing
```
Replace all
=336  \\$atwo-dimensional moving image$2rdacontent
=336  \\$atwo-dimensional moving image$btdi$2rdacontent
Search options: Match case
```

Add field 336 if missing
```
Add/Delete field utility
Field: 336
Field data: \\$atwo-dimensional moving image$btdi$2rdacontent
Add field options: Add field only if not present
```

Delete field 337
```
Add/Delete field utility
Field: 337
Delete field
```

Add field 337
```
Add/Delete field utility
Field: 337
Field data: \\$acomputer$bc$2rdamedia
Add field
```

Delete field 338
```
Add/Delete field utility
Field: 338
Delete field
```

Add field 338
```
Add/Delete field utility
Field: 338
Field data: \\$aonline resource$bcr$2rdacarrier
Add field
```