### What we will cover

This page describes how to assert the metadata that the lodcould diagram requires. It is intended to help address [outstanding issues](https://github.com/timrdf/lodcloud/issues?state=open).

### What is first

* This page has the same intent as [validator.lod-cloud.net/levels](http://validator.lod-cloud.net/levels.html) and a W3C [wiki page](http://www.w3.org/wiki/TaskForces/CommunityProjects/LinkingOpenData/DataSets/CKANmetainformation#CKAN_resource_links), i.e., to describe what metadata should be provided (and how).
* [validator.lod-cloud.net/validate](http://validator.lod-cloud.net/validate.php) will check a [datahub.io](http://datahub.io) dataset for the metadata expected by the [LODCloud diagram](http://lod-cloud.net/).
* I [ramble](https://github.com/timrdf/DataFAQs/wiki/CKAN) at length about my less-than-awesome experiences using CKAN.
* [lift-ckan.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/ckan/lift-ckan.py) is a [SADI](https://github.com/timrdf/csv2rdf4lod-automation/wiki/SADI-Semantic-Web-Services-framework) service (or command line) that will return an RDF description of any CKAN dataset. Its results are much nicer than that provided by default CKAN installations and by [datahub.io](http://datahub.io); it uses best-practice vocabularies and "unpacks" the CKAN-y incantations that this page shows you how to make.

### Let's get to it

This list is incomplete and will develop as the need arises.

#### Namespace

_A URI that is a common string prefix of all the entity URIs in a void:Dataset_ [[VoID](http://vocab.deri.ie/void#uriSpace)]. For example, `http://data.example.org/id/person/joe` and `http://data.example.org/id/farm/sunnydale-fresh` are two URIs that share the namespace `http://data.example.org/id/`.

Edit the CKAN entry to add a "key"=`namespace` and "value" of, e.g., `http://data.example.org/id/`. For example, the following screen shot shows adding a namespace at http://datahub.io/dataset/edit/bio2rdf-chebi :

<img alt="entering the namespace" src="https://raw.github.com/timrdf/lodcloud/master/doc/ckan-metadata-entry/ckan-metadata-entry-namespace.png" width="75%"/>

An appropriate RDF expression of the same information would look like the following:

```
@prefix void:     <http://rdfs.org/ns/void#> .
@prefix datafaqs: <http://purl.org/twc/vocab/datafaqs#> .

<http://datahub.io/dataset/bio2rdf-chebi>
   a void:Dataset, datafaqs:CKANDataset;
   void:uriSpace <http://data.example.org/id/>;
.
```

#### SPARQL Endpoint

Add a [ckan] Resource with "format"=`api/sparql` and "name"=`SPARQL Endpoint` and "URL" of the SPARQL endpoint.

### What is next