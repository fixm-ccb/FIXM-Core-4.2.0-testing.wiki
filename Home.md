Welcome to the FIXM-Core-4.2.0-testing wiki!

# Requirements on the Markdown syntax for the FIXM User Manual

## Requirements on titles and headers

| Requirement   | Headers shall be exclusively identified using trailing ‘\#’ characters.          |
|:--------------|:---------------------------------------------------------------------------------|
| Example       | \# This header syntax is OK<br><br>This header syntax is NOT OK<br>==================== |
| Justification | The syntax is better supported and can be processed by scripts more easily.      |


| Requirement   | The title of a markdown page shall NOT be declared as a Markdown Header            |
|:--------------|:-----------------------------------------------------------------------------------|
| Example       | TODO<br><br>\# Wrong declaration of the title of page                              |
| Justification | If the title of the page is marked as a title, it gets duplicated in the sidebar. |

## Requirements on code blocks

| Requirement   | A code block illustrating a good practice shall be preceded by the following syntax<br>TODO |
|:--------------|:----------------------------------------------------------------------------------------|
| Example       | TODO                                                                                    |
| Justification | Have a simple and consistent approach for flagging FIXM example to be followed.         |


| Requirement   | A code block illustrating a bad / incorrect practice shall be preceded by the following syntax<br>TODO |
|:--------------|:----------------------------------------------------------------------------------------|
| Example       | TODO                                                                                    |
| Justification | Have a simple and consistent approach for flagging FIXM example NOT to be followed.     |


## Requirements on tables

| Requirement   | A table shall NOT contain code blocks                         |
|:--------------|:--------------------------------------------------------------|
| Example       | N/A                                                           |
| Justification | Code Blocks inserted inside table are not displayed properly. |

## Requirements on images

| Requirement   | TODO |
|:--------------|:-----|
| Example       |      |
| Justification |      |

## Requirements on external references

| Requirement   | All markdown files shall consistently end with the following list of external references:TODO |
|:--------------|:---------------------------------------------------------------------------------------------|
| Example       | TODO                                                |
| Justification | Having the same list of references available will facilitate the reuse and maintenance of these reference across the whole FIXM User Guide. |
