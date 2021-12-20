# 020 Edits

### Link to task file: https://github.com/UNTCMS/MarcEdit-Tasks/blob/9d880492afa847d9b8c94c0272aca62310957849/020.task

## Scope
{Plain English explanation of what the task does here here}

## Special knowledge
{Any special knowledge would go here. For example, how to create Loops}

## Steps
_Loop 1: Repeat until 0 changes_

Remove double spaces.

	(^=020  .*\s)\s
	$1

Remove spaces at the end of the field.

	(^=020.*)\s$
	$1

Delete $c and all data after.

	(^=020.*)\$c.*
	$1

Remove unnecessary punctuation at the end of the field.

	(^=020.*)[:;]$
	$1

Delete subfields with no data.

	(^=020.*)\$.$
	$1

_End of Loop 1_

Add parentheses to $q if missing. _Loop: Repeat until 0 changes._

	(^=020.*[^;]\$q)([^\(].*)
	$1($2)

Add missing space before colon or semicolon in parentheses. _Loop: Repeat until 0 changes._

	(^=020.*\(.*\S)([:;])
	$1 $2

Add space after colon or semicolon in parentheses if missing and not followed by $. _Loop: Repeat until 0 changes._

	(^=020.*\(.*[:;])([^\s\$])
	$1 $2

Replace colon-space in parentheses with ;$q. _Loop: Repeat until 0 changes._

	(^=020.*\(.*\s):\s
	$1;$q

Replace semicolon-space in parentheses with ;$q. _Loop: Repeat until 0 changes._

	(^=020.*\(.*\s;)\s
	$1$q

Add $q before parenthesis. _Loop: Repeat until 0 changes._

	(^=020.*)\s(\(.*)
	$1$q$2

	(^=020.*[^q])(\(.*)
	$1$q$2

If more than one set of parentheses, combine into a single set. _Loop: Repeat until 0 changes._

	(^=020.*\$q\(.*)\)\$q\(
	$1 ;$q

Remove parentheses within parentheses. _Loop: Repeat until 0 changes._

	(^=020.*\$q\([^\)]+)\$q\((.*)\)(.*\))
	$1 ;$q$2$3

	(^=020.*\$q\()\$q\((.*)\)(.*\))
	$1$2$3

Delete qualifiers without proper subfield coding or punctuation.

	(^=020  ..\$.[\dX]*)\s.*
	$1

Change to $z for ISBNs in $a for the print version (i.e., hbk., alk. paper, etc.).

	(^=020.*)\$a(.*[Pp]aper)
	$1$z$2


	(^=020.*)\$a(.*[Cc]loth)
	$1$z$2


	(^=020.*)\$a(.*[PpHh]bk)
	$1$z$2


	(^=020.*)\$a(.*[Pp]rint)
	$1$z$2


	(^=020.*)\$a(.*[Hh]ard)
	$1$z$2

