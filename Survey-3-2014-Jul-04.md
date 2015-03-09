### What is first

* [DataFAQs/LOD Cloud](https://github.com/timrdf/DataFAQs/wiki/LOD-Cloud) provides an alternative (and less complete) overview.
* **Apr 2013**, [Survey 0](https://github.com/timrdf/lodcloud/wiki/Survey-0-2013-Apr-15-methods) ran an epoch for 338 [lodcloud group](http://datahub.io/group/lodcloud) datasets.
* **Jun 2013**, [Survey 1](https://github.com/timrdf/lodcloud/wiki/Survey-1-2013-Jun-22-methods) ran epochs for 337 [lodcloud group](http://datahub.io/group/lodcloud) and 902 [tagged 'lod'](http://datahub.io/dataset?tags=lod) datasets.
* **Jun 2013**, [Survey 2](https://github.com/timrdf/lodcloud/wiki/Survey-2-2013-Jun-22-methods) ran an epoch for 900 [tagged 'lod'](http://datahub.io/dataset?tags=lod) datasets.
* **Feb 2014**, [IPAW 2014 The State of the Linked PROV Cloud](https://github.com/timrdf/prizms/wiki/Publication:-IPAW-2014#2-the-state-of-the-linked-prov-cloud) uses a custom [retrieval trigger](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Triggers#1-retrieval-triggers) (instead of doing a DataFAQs epoch) to find PROV terms in OpenLink's LOD Cache SPARQL endpoint.
* **Apr 2014**, [Wave of Arrivals](https://github.com/timrdf/lodcloud/wiki/Analysis:-lodcloud-wave-of-arrivals) ran epochs for [lodcloud group](http://datahub.io/group/lodcloud) datasets and for [tagged 'lod'](http://datahub.io/dataset?tags=lod) datasets to produce the bar chart at http://lodcloud.tw.rpi.edu/lodcloud-wave-of-arrivals.

<a href="https://github.com/timrdf/lodcloud/blob/master/doc/datafaqs-applied-to-lodcloud.pdf?raw=true">
<img src="https://github.com/timrdf/lodcloud/blob/master/doc/datafaqs-applied-to-lodcloud.png?raw=true"/></a>

### What we will cover

This page describes how we recreated [The Linking Open Data cloud diagram](http://lod-cloud.net/) from scratch for the those datasets already in [lodcloud group](http://datahub.io/group/lodcloud). We go further to visualize the full 900 [tagged 'lod'](http://datahub.io/dataset?tags=lod) datasets and analyzing the edit history of the datahub.io entries for each of the datasets.

### Let's get to it

#### Gathering descriptions of the LOD Cloud Bubbles

* The ~300 [lodcloud group](http://datahub.io/group/lodcloud) is based out of [source/datahub-io/lodcloud-group/version/faqt-brick](https://github.com/timrdf/lodcloud/tree/master/data/source/datahub-io/lodcloud-group/version/faqt-brick)
    * We've been inconsistent with choosing the [conversion:source_identifier](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Considerations-for-choosing-an-identifier-for-conversion:source_identifier) in the past.
        * The 2013-04-14 [data/faqs/lifted-ckan](https://github.com/timrdf/lodcloud/tree/master/data/faqs/lifted-ckan/faqt-brick), run by `me@laptop`, didn't require a source identifier, since it was done before we designed how to [Situate a FAqT Brick](https://github.com/timrdf/DataFAQs/wiki/Situating-a-FAqT-Brick-into-csv2rdf4lod-automation). We adopted its configuration for the current home at [datahub-io/lodcloud-group](https://github.com/timrdf/lodcloud/tree/master/data/source/datahub-io/lodcloud-group/version/faqt-brick) (with [this commit](https://github.com/timrdf/lodcloud/commit/e91d4a89c86a7bc49d8fe67191581469268d332a)) into its current "datahub-io" source.
        * The 2013-06-04 [us/how-o-is-lod](https://github.com/timrdf/lodcloud/blob/master/data/source/us/how-o-is-lod/version/faqt-brick/epoch.ttl), run by `lodcloud@datafaqstest`, does the same analysis.
        * It could have also been [lodcloud](https://github.com/timrdf/lodcloud/tree/master/data/source/lodcloud) since really the data is coming from "everywhere" including ourselves, but most of the dataset listings come from datahub.io and most datasets don't provide good metadata about themselves (so, this time we chose [datahub-io](https://github.com/timrdf/lodcloud/tree/master/data/source/datahub-io)).
    * Run and published as `lodcloud@lodcloud`
    * A first epoch was run on [2014-07-04](http://lodcloud.tw.rpi.edu/graph/http/purl.org/twc/lodcloud/source/datahub-io/dataset/lodcloud-group/version/2014-07-06), but after some inspection and issues documented on [the datasets's wiki page](Dataset datahub io lodcloud group), we ran a second epoch on [2014-07-06](http://lodcloud.tw.rpi.edu/graph/http/purl.org/twc/lodcloud/source/datahub-io/dataset/lodcloud-group/version/2014-07-06) to fix some of the completeness issues.

* The ~900 [lod tag](http://datahub.io/dataset?tags=lod) is based out of [source/datahub-io/lod-tag/version/faqt-brick](https://github.com/timrdf/lodcloud/tree/master/data/source/datahub-io/lod-tag/version/faqt-brick)
    * Previous runs of this kind of epoch:
        * The `2013-06-22` from [us/lod-tag](https://github.com/timrdf/lodcloud/tree/master/data/source/us/lod-tag/version/faqt-brick) was run by `lodcloud@datafaqstest`
        * The [2014-04-07](http://lodcloud.tw.rpi.edu/graph/http/purl.org/twc/lodcloud/source/us/dataset/lod-tag/version/2014-04-07) from [us/lod-tag](http://lodcloud.tw.rpi.edu/graph/http/purl.org/twc/lodcloud/source/us/dataset/lod-tag/version/2014-04-07) was run by `lodcloud@lodcloud`, but [isn't in version control](https://github.com/timrdf/lodcloud/tree/master/data/source/us/lod-tag).
    * [2014-07-07](http://lodcloud.tw.rpi.edu/graph/http/purl.org/twc/lodcloud/source/datahub-io/dataset/lod-tag/version/2014-07-07) run and published by `lodcloud@lodcloud`.

#### Making the Living LOD Cloud Diagram

Used [cache-queries.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-cache-queries.sh) in [data/source/us/the-living-lod-cloud/version/2014-Jul-05/retrieve.sh](https://github.com/timrdf/lodcloud/blob/master/data/source/us/the-living-lod-cloud/version/2014-Jul-05/retrieve.sh).

<a href="https://github.com/timrdf/lodcloud/tree/master/data/source/us/the-living-lod-cloud/version/2014-Jul-08/manual"><img src="https://raw.githubusercontent.com/timrdf/lodcloud/master/data/source/us/the-living-lod-cloud/version/2014-Jul-08/manual/the-living-lod-cloud_2014-07-06.png"/></a>

We recovered [lodcloud-diagram.rq](https://github.com/timrdf/lodcloud/blob/master/data/source/us/the-living-lod-cloud/src/lodcloud-diagram.rq) from the "2013-Apr-15 effort".

TODO:
* We should fill in the originally-intended tie to http://datahub.io/dataset/the-living-lod-cloud

#### Filtering / coloring datasets by survey results

We can gob on the RDF from [[Survey 1 2013 Jun 22 methods]] to change the view of the lodcloud diagram.

TODO:
* fix of the conversion to include those about datasets in the 2011 lodcloud diagram.
* CONSTRUCT from the survey dataset, UNION into the-living-lodcloud that goes into VSR.
* modify [linksets.vsr](https://github.com/timrdf/vsr/blob/master/src/xsl/from/linksets.vsr.xsl) to blacklist/color according to the new characteristics (responded, new diagram yes/no, etc).

#### Making the revision candlesticks

[datahub-io/dataset-entry-revisions](https://github.com/timrdf/lodcloud/tree/master/data/source/datahub-io/dataset-entry-revisions) caches two queries for the dataset entry revisions (e.g. [that of nomenclator-asturias](http://datahub.io/dataset/activity/nomenclator-asturias). One query for the ~300 lodcloud-group datasets, another for ~900 lod-tag datasets.

We recovered [dataset-revisions.rq](https://github.com/timrdf/lodcloud/blob/master/data/faqs/lifted-ckan/faqt-brick/dataset-revisions.rq) from the "2013-Apr-15 effort" to [here](https://github.com/timrdf/lodcloud/blob/master/data/source/datahub-io/dataset-entry-revisions/src/dataset-revisions.rq), so that it has it's [own proper dataset](https://github.com/timrdf/lodcloud/tree/master/data/source/datahub-io/dataset-entry-revisions). <strike>Note that it only shows the [264](http://lodcloud.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+void%3A+++++++%3Chttp%3A%2F%2Frdfs.org%2Fns%2Fvoid%23%3E%0D%0Aprefix+conversion%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fconversion%2F%3E%0D%0Aprefix+datafaqs%3A+++%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fdatafaqs%23%3E%0D%0Aprefix+prov%3A+++++++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+dcterms%3A++++%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0A%0D%0A%0D%0Aselect+count%28distinct+%3Fdataset%29%0D%0Awhere+%7B%0D%0A+++%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fdatahub-io%2Fdataset%2Flodcloud-group%3E%0D%0A++++++void%3Asubset+%3Fversion+.%0D%0A++++++++++++++++++%3Fversion+a+conversion%3AVersionedDataset%3B%0D%0A+++++++++++++++++++++dcterms%3Amodified+%3Fdate+.%0D%0A+++%23+This+filter+should+be+replaced+with+something+to+bind+the+one+with+max%28date%29...%0D%0A+++filter%28%3Fversion+%3D+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Flodcloud%2Fsource%2Fdatahub-io%2Fdataset%2Flodcloud-group%2Fversion%2F2014-07-06%3E%29%0D%0A+++graph+%3Fversion+%7B%0D%0A++++++%3Fdataset++++++++++++++++++++%23+%3Chttp%3A%2F%2Fdatahub.io%2Fdataset%2F2000-us-census-rdf%3E%0D%0A+++++++++a+datafaqs%3ACKANDataset%3B%0D%0A+++++++++prov%3AwasDerivedFrom+%3Frevision%0D%0A++++++.%0D%0A++++++%3Frevision%0D%0A+++++++dcterms%3Acreated++++++%3Fcreated%3B%0D%0A+++++++dcterms%3Adescription++%3Fdescription%3B%0D%0A+++++++prov%3AwasAttributedTo+%3Fagent+.%0D%0A+++%7D%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on) lodcloud group datasets; we'd need to run a datafaqs [epoch against the full 900 tagged](https://github.com/timrdf/lodcloud/tree/master/data/source/datahub-io/lod-tag/version/faqt-brick) to get that one</strike>.

<img src="https://raw.githubusercontent.com/timrdf/lodcloud/master/data/source/datahub-io/dataset-entry-revisions/version/2014-Jul-08/manual/lod-tag.rq.csv.png"/>

It would be really nice to reimplement this using VSR...

#### Centrifuging the 900 datasets

[Centrifuge](https://github.com/timrdf/vsr/wiki/Centrifuge) 

TODO:
* Pass the-living-lod-cloud's CONSTRUCT through [edu.rpi.tw.visualization.graph.layout.centrifuge.Centrifuge](https://github.com/timrdf/vsr/blob/master/src/java/edu/rpi/tw/visualization/graph/layout/centrifuge/Centrifuge.java)
* Pass ^ through spo-balance:Tablizer.java to get vsr:row and vsr:col.
* Pass ^ through [linksets.vsr](https://github.com/timrdf/vsr/blob/master/src/xsl/from/linksets.vsr.xsl) to scale vsr:row/vsr:col by a fixed constant (IF a previous x,y is not given).

#### A radial view of all 900 datasets

An alternative to [Centrifuge](https://github.com/timrdf/vsr/wiki/Centrifuge) is to plot the datasets into a radial, where the angle is a function of the void:uriSpace (inspired from our [BTC analysis](https://github.com/timrdf/DataFAQs/wiki/Billion-Triples-Challenge)) and the radius is proportional to the inverse of the dataset entry creation date.