##[Incorporate MICE](Incorporating-MICE)
##[BigSemantics Home](https://github.com/ecologylab/BigSemantics/wiki)

## Service Demo

### Get Metadata
`var SEMANTIC_SERVICE_URL = "http://ecology-service.cse.tamu.edu/BigSemanticsService/";`

`function getMetadata(url)`
`{`
`var requestURL= SEMANTIC_SERVICE_URL + "metadata.jsonp?callback=" + "metadataCallback" + "&url=" + encodeURIComponent(url);`
`var script = document.createElement('script');`
	`script.src = requestURL;`
	`document.head.appendChild(script);`
`}`

`function metadataCallback(rawMetadata)`
`{`
`console.log(rawMetadata);`
`}`