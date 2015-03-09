### What is first

See [[Survey 3 2014 Jul 04]] for an overview of analyses.

#### The data

[source/us/lodcloud-wave-of-arrivals/version/2014-Apr-24](https://github.com/timrdf/lodcloud/tree/master/data/source/us/lodcloud-wave-of-arrivals/version/2014-Apr-24) contains the materials to draw from DataFAQs epochs in http://lodcloud.tw.rpi.edu/sparql's GRAPHs `http://purl.org/twc/lodcloud/source/us/dataset/lod-tag/version/2014-04-07` and `http://purl.org/twc/lodcloud/source/datahub-io/dataset/lodcloud-group/version/2014-Apr-22` and groups them by their month of creation.

The materials for the DataFAQs epochs above are probably [source/datahub-io/lod-tag/version/faqt-brick](https://github.com/timrdf/lodcloud/tree/master/data/source/datahub-io/lod-tag/version/faqt-brick) and [source/datahub-io/lodcloud-group/version/faqt-brick](https://github.com/timrdf/lodcloud/tree/master/data/source/datahub-io/lodcloud-group/version/faqt-brick), respectively (note that the `source/us` was moved to the more appropriate `source/datahub-io`).

#### The view

This page describes how http://lodcloud.tw.rpi.edu/lodcloud-wave-of-arrivals was implemented using [LODSPeaKr](https://github.com/alangrafu/lodspeakr/wiki).

Based on [how to set up a service](https://github.com/alangrafu/lodspeakr/wiki/Example%3A-How-to-set-up-a-service), we created a stub service as the production user:

```
lodcloud@lodcloud:/var/www/lodspeakr$ utils/lodspk.sh create service lodcloud-wave-of-arrivals html
services.lodcloud-wave-of-arrivals created/modified successfully!
```

Then updated the query file [/var/www/lodspeakr/components/services/lodcloud-wave-of-arrivals/queries/main.query](https://github.com/timrdf/lodcloud/blob/master/lodspeakr/components/services/lodcloud-wave-of-arrivals/queries/main.query) and the HTML view template  [/var/www/lodspeakr/components/services/lodcloud-wave-of-arrivals/html.template](https://github.com/timrdf/lodcloud/blob/master/lodspeakr/components/services/lodcloud-wave-of-arrivals/html.template).

When no results show up, [debugging](https://github.com/alangrafu/lodspeakr/wiki/Debugging-components) comes in handy.

Print JSON, with [skipping the last comma](https://github.com/alangrafu/lodspeakr/wiki/How-to-use-results#not-the-last-value).

http://stackoverflow.com/questions/217957/how-to-print-debug-messages-in-the-google-chrome-javascript-console


http://bost.ocks.org/mike/bar/ [d3](https://github.com/timrdf/vsr/wiki/d3)