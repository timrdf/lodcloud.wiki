### What we will cover

This page describes the methods to perform [[Survey 2 2013 Jun 22]] of 900 [tagged 'lod'](http://datahub.io/dataset?tags=lod) datasets.

### Let's get to it

* Executed [data/source/us/lod-tag/version/faqt-brick/epoch.ttl](https://github.com/timrdf/lodcloud/blob/master/data/source/us/lod-tag/version/faqt-brick/epoch.ttl) as `lodcloud@datafaqstest` led to epoch `2013-06-22`.
* Developed [df-publish-epoch-via-cr.sh](https://github.com/timrdf/DataFAQs/blob/master/bin/df-publish-epoch-via-cr.sh) to [Situate a FAqT Brick into csv2rdf4lod automation](https://github.com/timrdf/DataFAQs/wiki/Situating-a-FAqT-Brick-into-csv2rdf4lod-automation).
* Data published [in graph http://datafaqstest.tw.rpi.edu/source/us/dataset/lod-tag/version/2013-06-22](http://datafaqstest.tw.rpi.edu/graph/http/datafaqstest.tw.rpi.edu/source/us/dataset/lod-tag/version/2013-06-22).
* Reused [[Survey 0 2013 Apr 15 methods]]'s [dataset-revisions.rq](https://github.com/timrdf/lodcloud/blob/master/data/faqs/lifted-ckan/faqt-brick/dataset-revisions.rq) (results [as html](http://datafaqstest.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+void%3A+++++%3Chttp%3A%2F%2Frdfs.org%2Fns%2Fvoid%23%3E%0D%0Aprefix+datafaqs%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fdatafaqs%23%3E%0D%0Aprefix+prov%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0A%0D%0A%0D%0Aselect+%3Fdataset+%3Frevision+%3Fcreated+%3Fagent+%3Fdescription%0D%0Awhere+%7B%0D%0A+GRAPH+%3Chttp%3A%2F%2Fdatafaqstest.tw.rpi.edu%2Fsource%2Fus%2Fdataset%2Flod-tag%2Fversion%2F2013-06-22%3E+%7B+%0D%0A+++%3Fdataset++++++++++++++++++++%23+%3Chttp%3A%2F%2Fdatahub.io%2Fdataset%2F2000-us-census-rdf%3E%0D%0A++++++a+datafaqs%3ACKANDataset%3B%0D%0A++++++prov%3AwasDerivedFrom+%3Frevision%0D%0A+++.%0D%0A+++%3Frevision%0D%0A++++dcterms%3Acreated++++++%3Fcreated%3B%0D%0A++++dcterms%3Adescription++%3Fdescription%3B%0D%0A++++prov%3AwasAttributedTo+%3Fagent+.%0D%0A+%7D%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on) / [as csv](http://datafaqstest.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+void%3A+++++%3Chttp%3A%2F%2Frdfs.org%2Fns%2Fvoid%23%3E%0D%0Aprefix+datafaqs%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fdatafaqs%23%3E%0D%0Aprefix+prov%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0A%0D%0A%0D%0Aselect+%3Fdataset+%3Frevision+%3Fcreated+%3Fagent+%3Fdescription%0D%0Awhere+%7B%0D%0A+GRAPH+%3Chttp%3A%2F%2Fdatafaqstest.tw.rpi.edu%2Fsource%2Fus%2Fdataset%2Flod-tag%2Fversion%2F2013-06-22%3E+%7B+%0D%0A+++%3Fdataset++++++++++++++++++++%23+%3Chttp%3A%2F%2Fdatahub.io%2Fdataset%2F2000-us-census-rdf%3E%0D%0A++++++a+datafaqs%3ACKANDataset%3B%0D%0A++++++prov%3AwasDerivedFrom+%3Frevision%0D%0A+++.%0D%0A+++%3Frevision%0D%0A++++dcterms%3Acreated++++++%3Fcreated%3B%0D%0A++++dcterms%3Adescription++%3Fdescription%3B%0D%0A++++prov%3AwasAttributedTo+%3Fagent+.%0D%0A+%7D%0D%0A%7D&format=text%2Fcsv&timeout=0&debug=on)).
    * Query didn't have results. [lift-ckan](http://aquarius.tw.rpi.edu/projects/datafaqstest/sadi-services/lift-ckan) was specified in [epoch.ttl](https://github.com/timrdf/lodcloud/blob/master/data/faqs/lifted-ckan/faqt-brick/epoch.ttl#L54)
    * Query works against `faqt-brick/__PIVOT_epoch/2013-06-22/__PIVOT_dataset/datahub.io/dataset/nvs/augmentation-1.rdf`
    * Jena riot errors when loading `data/source/us/lod-tag/version/2013-06-22/publish/us-lod-tag-2013-06-22.ttl`
    * `<http://www.w3.org/ns/dcat#accessURL> <http://mlode.nlp2rdf.org/sparql?default-graph-uri=http%3A%2F%2Fmlode.nlp2rdf.org&
query=DESCRIBE+<http%3A%2F%2Flingweb.eva.mpg.de%2Fids%2Flanguage%2F61\u003E&format=text%2Fturtle> .`
    * Occurs in `2013-06-22/__PIVOT_dataset/datahub.io/dataset/ids/post.nt.rdf`
    * Documented as [#345](https://github.com/timrdf/csv2rdf4lod-automation/issues/345)
* Want to rerun [Centrifuge](https://github.com/timrdf/vsr/wiki/Centrifuge) on the VoID Linkset graph.

### What is next

* [[Survey 3 2014 Jul 04]]