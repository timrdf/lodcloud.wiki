### Prereqs

Based on [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing%20Prizms):

* git@github.com:timrdf/lodcloud.git
* http://datahub.io/dataset/the-living-lod-cloud

### Bootstrap

Based on [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing%20Prizms):

```
sudo apt-get update; sudo apt-get install curl
cd; bash < <(curl -sL http://purl.org/twc/install/prizms | grep -v "^#..bin/bash$")
```

### Review, Understand, and Set the Eight Configuration Parameters

We're [using a purl.org namespace](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Using-purl.org-to-publish-Linked-Data-vocabularies) for this project (http://purl.org/twc/lodcloud ), for additional portability. 

Based on [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing%20Prizms):

```
opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --proj-user lodcloud --repos git@github.com:timrdf/lodcloud.git --upstream-ckan --our-base-uri http://purl.org/twc/lodcloud  --our-source-id tw-rpi-edu --our-datahub-id the-living-lod-cloud
```

Slight tweaks when deploying the lodcloud site onto datafaqs.tw.rpi.edu:

```
opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --proj-user prizms --repos git@github.com:timrdf/lodcloud.git --upstream-ckan --our-base-uri http://datafaqs.tw.rpi.edu  --our-source-id datafaqs-tw-rpi-edu --our-datahub-id
```

