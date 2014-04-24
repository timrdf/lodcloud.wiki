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