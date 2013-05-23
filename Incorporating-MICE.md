## Things to Include
To use MICE, the MICE css and js files must be included in your HTML file.

It'll probably look something like this:
```javascript
<link href="mice.css" rel="stylesheet" type="text/css">
<script type="text/javascript" src="mice.js"></script>
```

Next up, you'll need to give the MICE somewhere to live on your HTML page. In the _body_ tag, simple create a _div_. It could look something like this:
```javascript
<body>
<div id="myMice"></div>
</body>
```

At the very end of the _body_, you must initiate the MICE Metadata render. The _body_ should now look like this:

```javascript
<body>
   <div id="myMice"></div>

   <script>
      MetadataRenderer.initMetadataRenderings();
   </script>

</body>
```

## Using MICE

To give MICE a target URL and render the In-Context Expander with the metadata, you need to include a single call the MetadataRenderer in your javascript code. The _addMetadataDisplay_ function takes three arguments: 
* The _div_ object where you want to render MICE
* The target URL (a string) to pull metadata from
* A boolean of whether or not the metadata is root metadata (Should generally be true, I think).

Your javascript code to use MICE will look something like this:
```javascript
  var url = http://www.amazon.com/Discovery-Daft-Punk/dp/B000059MEK/ref=sr_1_1?s=music&ie=UTF8&qid=1365793732;
  var content = document.getElementById("myMice");

  MetadataRenderer.addMetadataDisplay(content, url, true);
```