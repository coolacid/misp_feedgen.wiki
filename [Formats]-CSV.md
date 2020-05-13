## Type
`csv`

## Description
Writes a CSV file using the options bellow. Note: `headers` and `fields` use the [dotty notation](https://github.com/coolacid/misp_feedgen/wiki/Dotty-Notation).

## Options
`filename`
The path and filename for the file, global path is pre-pended 

`headers`
A list of headers in the order to be output which are placed on line 1

`fields`
A list of fields that should be exported, this uses dotted notation, please see wiki page

`Unrole`
A list of fields that should be unrolled into their own lines. 

By default, fields are returned as a comma separated field. This will unroll a list'ed field so that each entry becomes their own line. 
