Against http://lodcloud.tw.rpi.edu/sparql

http://datahub.io/group/lodcloud says 283 or 214 datasets, depending on if you look to the left or in the middle...


294 typed as datafaqs:CKANDataset, 240 typed as void:Dataset

```
prefix void:     <http://rdfs.org/ns/void#>
prefix datafaqs: <http://purl.org/twc/vocab/datafaqs#>
prefix tag:      <http://www.holygoat.co.uk/owl/redwood/0.1/tags/>

select count(distinct ?dataset)
where {
   graph <http://purl.org/twc/lodcloud/source/datahub-io/dataset/lodcloud-group/version/2014-07-04> {
      ?dataset                    # <http://thedatahub.org/dataset/DBpedia>
         a datafaqs:CKANDataset
   }
}
```