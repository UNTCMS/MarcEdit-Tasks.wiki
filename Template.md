# 020 Edits

### Link to task file:
https://github.com/UNTCMS/MarcEdit-Tasks/

## Scope
{Plain English explanation of what the task does here here}

## Special knowledge
{Any special knowledge would go here. For example, how to create Loops}

## Steps
Remove double spaces.

	(^=020  .*\s)\s
	$1

Remove spaces at the end of the field.

	(^=020.*)\s$
	$1