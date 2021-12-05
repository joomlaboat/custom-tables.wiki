# Original Custom Tables tag to Twig tag

Custom Tables is moving towards Twig

Original tags will be preserved - complete backward compatibility, you can use both type of tags, just keep in mind that original tags are processed before twig tags.

# URL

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

`{{ url.getInt({currenturl:string,paramname}) }}`

