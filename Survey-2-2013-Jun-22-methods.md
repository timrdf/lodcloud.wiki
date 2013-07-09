### What we will cover

This page describes the methods to perform [[Survey 2 2013 Jun 22]].

### Let's get to it

* Executed [data/source/us/lod-tag/version/faqt-brick/epoch.ttl](https://github.com/timrdf/lodcloud/blob/master/data/source/us/lod-tag/version/faqt-brick/epoch.ttl) as lodcloud user on lodcloud VM.
* Developed [df-publish-epoch-via-cr.sh](https://github.com/timrdf/DataFAQs/blob/master/bin/df-publish-epoch-via-cr.sh) to [Situate a FAqT Brick into csv2rdf4lod automation](https://github.com/timrdf/DataFAQs/wiki/Situating-a-FAqT-Brick-into-csv2rdf4lod-automation).
* Data published [in graph http://datafaqstest.tw.rpi.edu/source/us/dataset/lod-tag/version/2013-06-22](http://datafaqstest.tw.rpi.edu/graph/http/datafaqstest.tw.rpi.edu/source/us/dataset/lod-tag/version/2013-06-22).
* Want to reach back to [[Survey 0 2013 Apr 15 methods]] and reuse [dataset-revisions.rq](https://github.com/timrdf/lodcloud/blob/master/data/faqs/lifted-ckan/faqt-brick/dataset-revisions.rq).
    * Query didn't have results. [lift-ckan](http://aquarius.tw.rpi.edu/projects/datafaqstest/sadi-services/lift-ckan) was specified in [epoch.ttl](https://github.com/timrdf/lodcloud/blob/master/data/faqs/lifted-ckan/faqt-brick/epoch.ttl#L54)
    * Query works against `faqt-brick/__PIVOT_epoch/2013-06-22/__PIVOT_dataset/datahub.io/dataset/nvs/augmentation-1.rdf`
    * Jena riot errors when loading `data/source/us/lod-tag/version/2013-06-22/publish/us-lod-tag-2013-06-22.ttl`
    * `<http://www.w3.org/ns/dcat#accessURL> <http://mlode.nlp2rdf.org/sparql?default-graph-uri=http%3A%2F%2Fmlode.nlp2rdf.org&
query=DESCRIBE+<http%3A%2F%2Flingweb.eva.mpg.de%2Fids%2Flanguage%2F61\u003E&format=text%2Fturtle> .`
    * Occurs in `2013-06-22/__PIVOT_dataset/datahub.io/dataset/ids/post.nt.rdf` and `2013-06-22/__PIVOT_dataset/datahub.io/dataset/mlsa/post.nt.ttl`
* Want to rerun [Centrifuge](https://github.com/timrdf/vsr/wiki/Centrifuge) on the VoID Linkset graph.

### What is next