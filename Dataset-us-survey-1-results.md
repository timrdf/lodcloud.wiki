### What is first

See [[Survey 1 2013 Jun 22 methods]] for background on creating this dataset.

### Let's get to it

#### Getting oriented with the survey modeling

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

The [questions asked](http://lodcloud.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+prov%3A++++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+dcterms%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0Aprefix+pml%3A+++++%3Chttp%3A%2F%2Fprovenanceweb.org%2Fns%2Fpml%23%3E%0D%0A%0D%0Aselect+distinct+%3Fquestion%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fus%2Fdataset%2Fsurvey-1-results%2Fversion%2F2013-Jul-07%3E+%7B+%0D%0A++++%3Fanswer+a+pml%3AAnswer%3B%0D%0A++++++prov%3AwasDerivedFrom+%3Fquestion+.%0D%0A++%7D%0D%0A%7D%0D%0Aorder+by+%3Fquestion&format=text%2Fhtml&timeout=0&debug=on):

```
prefix prov:    <http://www.w3.org/ns/prov#>
prefix dcterms: <http://purl.org/dc/terms/>
prefix pml:     <http://provenanceweb.org/ns/pml#>

select distinct ?question
where {
  graph <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/version/2013-Jul-07> { 
    ?answer a pml:Answer;
      prov:wasDerivedFrom ?question .
  }
}
order by ?question
```

#### Meaning of "lod" tag

All respondents reported that ["lod" meant Linked Open Data](http://lodcloud.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+skos%3A++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0Aprefix+prov%3A++++++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+dcterms%3A+++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0Aprefix+pml%3A+++++++%3Chttp%3A%2F%2Fprovenanceweb.org%2Fns%2Fpml%23%3E%0D%0Aprefix+questions%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fus%2Fdataset%2Fsurvey-1-questions%2F%3E%0D%0A%0D%0Aselect+distinct+%3Flabel+%3Fdatahub+%3Fvalue%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fus%2Fdataset%2Fsurvey-1-results%2Fversion%2F2013-Jul-07%3E+%7B+%0D%0A++++%3Fspec+prov%3AspecializationOf+%3Fdatahub+.%0D%0A++++optional+%7B%0D%0A++++++%3Fanswer+a+pml%3AAnswer%3B%0D%0A++++++++prov%3AwasDerivedFrom+questions%3Alod_1_tag_Y_N%3B%0D%0A++++++++dcterms%3Asubject+%3Fspec%3B%0D%0A++++++++prov%3Avalue+%3Fvalue+.%0D%0A++++%7D%0D%0A++%7D%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fus%2Fdataset%2Fsurvey-1-questions%2Fversion%2F2014-Feb-19%3E+%7B%0D%0A++++questions%3Alod_1_tag_Y_N+skos%3AaltLabel+%3Flabel%0D%0A++%7D%0D%0A%7D%0D%0Aorder+by+%3Fanswer&format=text%2Fhtml&timeout=0&debug=on). Datasets already within the lodcloud group were not asked this question.

```
prefix skos:      <http://www.w3.org/2004/02/skos/core#>
prefix prov:      <http://www.w3.org/ns/prov#>
prefix dcterms:   <http://purl.org/dc/terms/>
prefix pml:       <http://provenanceweb.org/ns/pml#>
prefix questions: <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-questions/>

select distinct ?label ?datahub ?value
where {
  graph <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/version/2013-Jul-07> { 
    ?spec prov:specializationOf ?datahub .
    optional {
      ?answer a pml:Answer;
        prov:wasDerivedFrom questions:lod_1_tag_Y_N;
        dcterms:subject ?spec;
        prov:value ?value .
    }
  }
  graph <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-questions/version/2014-Feb-19> {
    questions:lod_1_tag_Y_N skos:altLabel ?label
  }
}
order by ?answer
```

#### Publishers' organization types

The [organization types](http://lodcloud.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+skos%3A++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0Aprefix+prov%3A++++++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+dcterms%3A+++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0Aprefix+pml%3A+++++++%3Chttp%3A%2F%2Fprovenanceweb.org%2Fns%2Fpml%23%3E%0D%0Aprefix+questions%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fus%2Fdataset%2Fsurvey-1-questions%2F%3E%0D%0A%0D%0Aselect+distinct+%3Fdatahub+%3Ftool%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fus%2Fdataset%2Fsurvey-1-results%2Fversion%2F2013-Jul-07%3E+%7B+%0D%0A++++%3Fspec+prov%3AspecializationOf+%3Fdatahub+.%0D%0A++++optional+%7B%0D%0A++++++%3Fanswer+a+pml%3AAnswer%3B%0D%0A++++++++prov%3AwasDerivedFrom+questions%3Alod_2_org_type%3B%0D%0A++++++++dcterms%3Asubject++++%3Fspec%3B%0D%0A++++++++dcterms%3Areferences+%3Ftool+.%0D%0A++++%7D%0D%0A++%7D%0D%0A%7D%0D%0Aorder+by+%3Fdatahub&format=text%2Fhtml&timeout=0&debug=on) for each dataset:

```
prefix skos:      <http://www.w3.org/2004/02/skos/core#>
prefix prov:      <http://www.w3.org/ns/prov#>
prefix dcterms:   <http://purl.org/dc/terms/>
prefix pml:       <http://provenanceweb.org/ns/pml#>
prefix questions: <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-questions/>

select distinct ?datahub ?tool
where {
  graph <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/version/2013-Jul-07> { 
    ?spec prov:specializationOf ?datahub .
    optional {
      ?answer a pml:Answer;
        prov:wasDerivedFrom questions:lod_2_org_type;
        dcterms:subject    ?spec;
        dcterms:references ?tool .
    }
  }
}
order by ?datahub
```

#### Tools used

The tools that [each dataset publisher used](http://lodcloud.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+skos%3A++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0Aprefix+prov%3A++++++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+dcterms%3A+++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0Aprefix+pml%3A+++++++%3Chttp%3A%2F%2Fprovenanceweb.org%2Fns%2Fpml%23%3E%0D%0Aprefix+questions%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fus%2Fdataset%2Fsurvey-1-questions%2F%3E%0D%0A%0D%0Aselect+distinct+%3Fdatahub+%3Ftool%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fus%2Fdataset%2Fsurvey-1-results%2Fversion%2F2013-Jul-07%3E+%7B+%0D%0A++++%3Fspec+prov%3AspecializationOf+%3Fdatahub+.%0D%0A++++optional+%7B%0D%0A++++++%3Fanswer+a+pml%3AAnswer%3B%0D%0A++++++++prov%3AwasDerivedFrom+questions%3Alod_3_tools%3B%0D%0A++++++++dcterms%3Asubject+%3Fspec%3B%0D%0A++++++++dcterms%3Areferences+%3Ftool+.%0D%0A++++%7D%0D%0A++%7D%0D%0A%7D%0D%0Aorder+by+%3Fdatahub&format=text%2Fhtml&timeout=0&debug=on):

```
prefix skos:      <http://www.w3.org/2004/02/skos/core#>
prefix prov:      <http://www.w3.org/ns/prov#>
prefix dcterms:   <http://purl.org/dc/terms/>
prefix pml:       <http://provenanceweb.org/ns/pml#>
prefix questions: <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-questions/>

select distinct ?datahub ?tool
where {
  graph <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/version/2013-Jul-07> { 
    ?spec prov:specializationOf ?datahub .
    optional {
      ?answer a pml:Answer;
        prov:wasDerivedFrom questions:lod_3_tools;
        dcterms:subject ?spec;
        dcterms:references ?tool .
    }
  }
}
order by ?datahub
```

Most popular tools (i.e. the [number of datasets published using each tool](http://lodcloud.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+skos%3A++++++%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0Aprefix+prov%3A++++++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+dcterms%3A+++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0Aprefix+pml%3A+++++++%3Chttp%3A%2F%2Fprovenanceweb.org%2Fns%2Fpml%23%3E%0D%0Aprefix+questions%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fus%2Fdataset%2Fsurvey-1-questions%2F%3E%0D%0A%0D%0Aselect+%28count%28distinct+%3Fdatahub%29+as+%3Fuses%29+%3Ftool%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fus%2Fdataset%2Fsurvey-1-results%2Fversion%2F2013-Jul-07%3E+%7B+%0D%0A++++%3Fspec+prov%3AspecializationOf+%3Fdatahub+.%0D%0A++++optional+%7B%0D%0A++++++%3Fanswer+a+pml%3AAnswer%3B%0D%0A++++++++prov%3AwasDerivedFrom+questions%3Alod_3_tools%3B%0D%0A++++++++dcterms%3Asubject+%3Fspec%3B%0D%0A++++++++dcterms%3Areferences+%3Ftool+.%0D%0A++++%7D%0D%0A++%7D%0D%0A%7D%0D%0Agroup+by+%3Ftool%0D%0Aorder+by+desc%28%3Fuses%29&format=text%2Fhtml&timeout=0&debug=on)):

```
prefix skos:      <http://www.w3.org/2004/02/skos/core#>
prefix prov:      <http://www.w3.org/ns/prov#>
prefix dcterms:   <http://purl.org/dc/terms/>
prefix pml:       <http://provenanceweb.org/ns/pml#>
prefix questions: <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-questions/>

select (count(distinct ?datahub) as ?uses) ?tool
where {
  graph <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/version/2013-Jul-07> { 
    ?spec prov:specializationOf ?datahub .
    optional {
      ?answer a pml:Answer;
        prov:wasDerivedFrom questions:lod_3_tools;
        dcterms:subject ?spec;
        dcterms:references ?tool .
    }
  }
}
group by ?tool
order by desc(?uses)
```

#### Resulting publications

```
prefix skos:      <http://www.w3.org/2004/02/skos/core#>
prefix prov:      <http://www.w3.org/ns/prov#>
prefix dcterms:   <http://purl.org/dc/terms/>
prefix pml:       <http://provenanceweb.org/ns/pml#>
prefix questions: <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-questions/>

select distinct ?datahub ?count
where {
  graph <http://purl.org/twc/lodcloud/source/us/dataset/survey-1-results/version/2013-Jul-07> { 
    ?spec prov:specializationOf ?datahub .
    optional {
      ?answer a pml:Answer;
        prov:wasDerivedFrom questions:lod_4_papers_Y_N;
        dcterms:subject    ?spec
        # TODO: prov:value
    }
  }
}
order by ?datahub
```

#### Resulting applications

#### Motivations to become part of the diagram

##### Difficulties with becoming part of the diagram

##### Helpfulness of validator

##### Another diagram?

#### Sustainability 

##### Still maintained?

##### Reproducibility

##### Factors against reproducibility

