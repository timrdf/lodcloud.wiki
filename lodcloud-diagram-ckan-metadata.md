### What is first

* [validator.lod-cloud.net/validate](http://validator.lod-cloud.net/validate.php) will check a [datahub.io](http://datahub.io) dataset for the metadata expected by the [LODCloud diagram](http://lod-cloud.net/).
* Both [validator.lod-cloud.net/levels](http://validator.lod-cloud.net/levels.html) and a W3C [wiki page](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation#CKAN_resource_links) attempt to describe what metadata should be provided (and how).
* I [ramble](https://github.com/timrdf/DataFAQs/wiki/CKAN) at length about my experiences using CKAN.

### What we will cover

This page describes how to assert the metadata that the lodcould diagram requires.

### Let's get to it

#### Namespace

What URI namespace are the instances in your Linked Data?

Edit the CKAN entry to add a "key"=`namespace` and "value" of, e.g., `http://data.example.org/id/`. For example, the following screen shot shows adding a namespace at http://datahub.io/dataset/edit/bio2rdf-chebi :

<img alt="entering the namespace" src="https://raw.github.com/timrdf/lodcloud/master/doc/ckan-metadata-entry/ckan-metadata-entry-namespace.png" width="75%"/>

### What is next