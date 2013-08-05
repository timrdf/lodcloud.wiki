### What is first

* [[Survey 1 2013 Jun 22]] contains the survey questions

### Let's get to it

This page describes how we implemented a survey of ~900 LOD dataset authors.

#### Arrangement

There are 337 [lodcloud datasets](http://datahub.io/group/lodcloud) and 902 [datasets tagged 'lod'](http://datahub.io/dataset?tags=lod).

How much overlap?

#### Methods

The Prizms node at http://datafaqstest.tw.rpi.edu has two [FAqT Brick](https://github.com/timrdf/DataFAQs/wiki/Situating-a-FAqT-Brick-into-csv2rdf4lod-automation) datasets that survey the lod datasets:
* [how-o-is-lod](https://github.com/timrdf/lodcloud/tree/master/data/source/us/how-o-is-lod/version/faqt-brick) gathers the VoID metadata for the 337 lodcloud datasets, and describes the named graphs in any SPARQL endpoint that is mentioned.
* [lod-tag](https://github.com/timrdf/lodcloud/tree/master/data/source/us/lod-tag/version/faqt-brick) gathers the VoID metadata for the 902 lod tag datasets, and describes the named graphs in any SPARQL endpoint that is mentioned.

The two datasets above lost contact information that is available in the original CKAN entries, so we had to create more direct datasets.

[datahub.io lod tag contacts](https://docs.google.com/spreadsheet/ccc?key=0ArTeDpS4-nUDdGdIN3JMQzNScUQwZE5waU1aWDVEYWc#gid=0)

The email responses are archived on an unpublished branch (`sending-survey-1`) of the prizms repository at `data/source/us/survey-1-responses/version/2012-Jul-03/source/lodcloud-survey-1.mbox` and `data/source/us/survey-1-responses/version/2012-Jul-03/source/lodcloud-survey-1/`.