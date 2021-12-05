# Original Custom Tables tag to Twig tag

Custom Tables is moving towards Twig

Original tags will be preserved - complete backward compatibility, you can use both type of tags, just keep in mind that original tags are processed before twig tags.

# FIELDS

## Number of fields

Twig:

`{{ fields.length }}`


## List of fields in JSON format

Original:

Returns list of table fields in JSON format, the list includes: field name, field title, type and parameters

`{table:field}`

Twig:

`{{ fields.json }}`


# URL

## Current URL

Original:

`{currenturl:Type,Param}`

Twig:

`{{ url.link }}`

`{{ url.getInt("Param",|default value|) }}`

`{{ url.getString("Param",|default value|) }}`

`{{ url.getUInt("Param",|default value|) }}`

`{{ url.getFloat("Param",|default value|) }}`

`{{ url.getWord("Param",|default value|) }}`

`{{ url.getCmd("Param",|default value|) }}`

`{{ url.getStringAndEncode("Param",|default value|) }}`

`{{ url.getStringAndDecode("Param",|default value|) }}`

`{{ url.Itemid }}`

`{{ url.base64 }}`

`{{ url.set("Param","Value") }}`

Backward compatibility example (here we tell twig what parameter to read from the query):

url: http://localhost/?paramname=b&b=5

`{{ url.getInt("{currenturl:string,paramname}") }}`

The value of parameter "b" will be returned.

Just to read value of parameter "b" using twig tag:

`{{ url.getInt("b") }}`

## Server variables

Original:

`{server:Param}`

Twig:

`{{ url.server("Param") }}`

Example:

`{{ url.server("REMOTE_ADDR") }}` - this will return user IP address

# HTML

## Link to previous page (go back to catalog)

Original:

`{gobackbutton:Icon Image,Attributes,Label,Custom Redirect Link}`

Twig:

`{{ html.goback | raw }}`

or

`{{ html.goback(|"Label"|,|"Icon Image"|,|"Attributes"|,|"Custom Redirect Link"|) | raw }}`

all parameters are optional.


## Print button (link)

Original:

`{print}`

Twig:

`{{ html.print | raw }}`

or

`{{ html.print(|"class name"|) | raw }}`

parameter is optional.

## Format button (link to formatted page: csv,json and xml)

Original:

`{format:format,link_type,image,image_size,alias}`

Twig:

`{{ html.format("format","link_type","image",image_size,"alias","csv_separator_character"}`

# DOCUMENT

## Meta Keywords

Original:

`{metakeywords:MetaKeywords}`

Twig:

`{{ document.setMetaKeywords("MetaKeywords") }}`

## Meta Description

Original:

`{metadescription:Description}`

Twig:

`{{ document.setMetaDescription("description") }}`

## Page Title

Original:

`{pagetitle:Page Title}`

Twig:

`{{ document.setPageTitle("Page Title") }}`

## Head script

Original:

`{headtag:Head Tag Or Script}`

Twig:

`{{ document.setHeadTag("Head Tag Or Script") }}`

## Include Layout

Original:

`{layout:Layout Name}`

Twig:

`{{ document.layout("Layout Name") }}`