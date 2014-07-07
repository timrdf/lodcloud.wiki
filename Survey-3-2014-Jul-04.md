#### Gathering descriptions of the LOD Cloud Bubbles

[[Dataset datahub io lodcloud group]]

The [conversion:source_identifier](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Considerations-for-choosing-an-identifier-for-conversion:source_identifier) could have been [lodcloud](https://github.com/timrdf/lodcloud/tree/master/data/source/lodcloud), but most of the dataset listings come from datahub.io and most datasets don't provide good metadata about themselves. So, we'll use [source datahub-io and dataset lodcloud-group](https://github.com/timrdf/lodcloud/tree/master/data/source/datahub-io/lodcloud-group/version).

We're adopting [data/faqs/lifted-ckan](https://github.com/timrdf/lodcloud/tree/master/data/faqs/lifted-ckan/faqt-brick) and [situating it](https://github.com/timrdf/DataFAQs/wiki/Situating-a-FAqT-Brick-into-csv2rdf4lod-automation) ([with this commit](https://github.com/timrdf/lodcloud/commit/e91d4a89c86a7bc49d8fe67191581469268d332a)), and running it in `~lodcloud/prizms/lodcloud/data/source/datahub-io/lodcloud-group/version/faqt-brick`

The Jul 04 epoch is loaded into [this named graph](http://lodcloud.tw.rpi.edu/graph/http/purl.org/twc/lodcloud/source/datahub-io/dataset/lodcloud-group/version/2014-07-04). Wiki page about the dataset at [[Dataset datahub io lodcloud group]].

#### Making the Living LOD Cloud Diagram

We recovered [lodcloud-diagram.rq](https://github.com/timrdf/lodcloud/blob/master/data/source/us/the-living-lod-cloud/src/lodcloud-diagram.rq) from the "2013-Apr-15 effort".

We should fill in the originally-intended tie to http://datahub.io/dataset/the-living-lod-cloud

Used [cache-queries.sh](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Script:-cache-queries.sh) in [data/source/us/the-living-lod-cloud/version/2014-Jul-05/retrieve.sh](https://github.com/timrdf/lodcloud/blob/master/data/source/us/the-living-lod-cloud/version/2014-Jul-05/retrieve.sh).

#### Making the revision candlesticks

We recovered [dataset-revisions.rq](https://github.com/timrdf/lodcloud/blob/master/data/faqs/lifted-ckan/faqt-brick/dataset-revisions.rq) from the "2013-Apr-15 effort" to [here](https://github.com/timrdf/lodcloud/blob/master/data/source/datahub-io/dataset-entry-revisions/src/dataset-revisions.rq), so that it has it's [own proper dataset](https://github.com/timrdf/lodcloud/tree/master/data/source/datahub-io/dataset-entry-revisions).