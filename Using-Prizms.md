We're [using a purl.org namespace](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Using-purl.org-to-publish-Linked-Data-vocabularies) for this project: http://purl.org/twc/lodcloud 

### Prereqs

Based on [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing%20Prizms)

* git@github.com:timrdf/lodcloud.git
* http://datahub.io/dataset/the-living-lod-cloud

### Bootstrap

Based on [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing%20Prizms)

```
sudo apt-get update; sudo apt-get install curl
cd; bash < <(curl -sL http://purl.org/twc/install/prizms | grep -v "^#..bin/bash$")
```

