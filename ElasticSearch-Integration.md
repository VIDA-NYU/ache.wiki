### Introduction

Integration with ElasticSearch was developed as a new type of ACHE's TargetStorage (i.e, ACHE stores crawled pages in ElasticSearch indexes instead of storing on file system).

### Index, types, and fields

Currently, ACHE indexes documents into two ElasticSearch types:
- `target`, for pages classified as on-topic by the page classifier
- `negative`, for pages classified as off-topic by the page classifier

Currently, these two types use the same schema, which has the following fields:
- `domain`: domain of the url
- `topPrivateDomain`:  top private domain of the url
- `url`: complete URL
- `title`: title of the page extracted from the html tag `<title>`
- `text`: clean text extract from html using Boilerpipe's DefaultExtractor
- `retrieved`: date when the time was fetched using ISO-8601 representation Ex: "2015-04-16T07:03:50.257+0000"
- `words`: array of strings with tokens extracted from the text content
- `wordsMeta`: array of strings with tokens extracted from tags `<meta>` of the html content
- `html`: raw html content


### Configuration
To use ElasticSearch, you need to enable the following lines in the configuration file `ache.yml`:


```yaml
target_storage.data_format.type: ELASTICSEARCH
target_storage.data_format.elasticsearch.host: localhost
target_storage.data_format.elasticsearch.port: 9300
target_storage.data_format.elasticsearch.cluster_name: elasticsearch
```

PS: `target_storage.data_format.elasticsearch.port` should point to the transport client port (which defaults to 9300), not the JSON API port. 


### Running ACHE using ElasticSearch storage

When running ACHE using ElasticSearch, you should provide the name of the ElasticSearch index that should be used in the command line using the following arguments: `-e <arg>` or `--elasticIndex <arg>`