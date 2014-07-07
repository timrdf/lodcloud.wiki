```
<http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/acorn-sat>
   a void:Dataset ;
   prov:specializationOf <http://datahub.io/dataset/acorn-sat> .

<http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/acorn-sat/lod_12_another_diagram_Y_N> 
   pml:Answer ;
   dcterms:subject <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/acorn-sat> ;
   prov:wasDerivedFrom <http://purl.org/twc/lodcloud/source/us/survey-1-questions/lod_12_another_diagram_Y_N> ;
   prov:value "true"^^xsd:boolean ;
   dcterms:description "Yes. It is a good reporting tool back to funding agencies acknowledging that there exist other efforts in the same domain (if any exist). If you are aware of other meteorological datasets, the benefits of integrating the data can be achieved." ;
```

```
prefix dcterms: <http://purl.org/dc/terms/>
prefix void:    <http://rdfs.org/ns/void#>
prefix prov:    <http://www.w3.org/ns/prov#>
prefix pml:     <http://provenanceweb.org/ns/pml#>

construct {
    ?answer a pml:Answer; dcterms:subject ?specialization .
    ?specialization prov:specializationOf ?datahub .
}
where {
  graph <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/version/2013-Jul-07> { 
    ?answer a pml:Answer; dcterms:subject ?specialization .
    ?specialization prov:specializationOf ?datahub .
  }
}
order by ?datahub
```