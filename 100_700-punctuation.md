# 100 Edits

## Link to task file:
{insert the link to the task file itself here-find this after uploading the file into the github}

## Scope
Cleans up the spacing and punctuation in the 1XX and 7XX fields.

## Special knowledge
{Any special knowledge would go here. For example, how to create Loops}

## Steps
Delete space after $a

	Replace all
	(=[167].{8})\s(.*)
	$1$2
	Search options: Use Regular Expressions

Correct the punctuation before $e.

	Replace all
	(=[167].*[^,-])(\$e.*)
	$1,$2
	Search options: Use Regular Expressions

	Replace all
	(=[167].*) (,\$e.*)
	$1$2
	Search options: Use Regular Expressions

	Replace all
	(=[167].*\w\w)\.(\$e)
	$1,$2
	Search options: Use Regular Expressions

	Replace all
	(=[167]00.*\?)(\$e)
	$1,$2
	Search options: Use Regular Expressions

{English version of the step}

	Swap field utility
	Original data: 
		Field: 
	Modified data: 
		Field: 

{Be sure that you have an actual tab in Word if copying and pasting; otherwise, you can copy and paste the tab above. I can't figure out how to insert a tab here in GitHub}

{For formatting nicety, include a return/line break between each step plus before and after a find/replace entry}

{Be sure to include all information for the boxes to check and/or fill out}

{one you are done editing this page, go to the table of contents and add a link to the new field, following the format of the other entries}

