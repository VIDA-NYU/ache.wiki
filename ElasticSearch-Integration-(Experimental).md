## ElasticSearch Integration (Experimental)

Integration with ElasticSearch is being developed as a new type of Target Storage (i.e, ACHE stores crawled pages in ElasticSearch indexes).

### Index, types, and fields

Currently, ACHE creates an index named "achecrawler", and indexes documents two ElasticSearch types:
- "target", for pages classified as on-topic by the page classifier
- "negative", for pages classified as off-topic by the page classifier

Currently, these two types use the same schema, which has the following fields:
- "domain": domain of the url
- "topPrivateDomain":  top private domain of the url
- "url": complete URL
- "title": title of the page extracted from the tag <title>
- "text": clean text extract from html using Boilerpipe's DefaultExtractor
- "fetched": date when the time was fetched using ISO-8601 representation Ex: "2015-04-16T07:03:50.257+0000"
- "words": array of strings with tokens extracted from the text content
- "wordsMeta": array of strings with tokens extracted from tags <meta> of the html content
- "html": raw html content