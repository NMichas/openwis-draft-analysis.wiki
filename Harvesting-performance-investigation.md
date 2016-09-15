# About this investigation
While testing the harvesting performance of GeoNetwork v4 (3.1.0-SNAPSHOT 991048eb763a39ba3cf4cf4d88d23f19e391ea1b) it was observed that harvesting speed was significantly impacted the more data was accumulated. Since the mechanics of how harvesting takes place in GeoNetwork was largely unknown to our team, we decided to analyse the source code, produce benchmarks and profile the source code. The results of this analysis follows.

## Notes   
1. To reduce preparation time we have used the "all embedded" version of GeoNetwork (e.g. `mvn jetty:run`). This is, obviously, the worst possible setup in terms of performance, however we were not so much interested in absolute times but rather in how such times get affected by the total number of records.
2. All tests were performed on modern hardware: macOS 10.11.6 (El Capitan), 2.5GHz i7 CPU, 1600MHz DDR3 RAM, SSD. Jetty was started as `MAVEN_OPTS="-Xmx4g -Dh2.maxCompactTime=300000" mvn -o jetty:run`.
3. During our tests we were only interested for OAI-MPH harvesting.

# Code walkthrough
The following figure presents an overview of source code calls sequence during harvesting:
[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/seq-diagram.png]]

* At the heart of the harvesting process there is [Quartz scheduler](http://www.quartz-scheduler.org/). All harvesting tasks, either manually triggered or automatically triggered via cron-like expressions, are executed as Quartz jobs.
* To manually trigger harvesting the user clicks on the *Harvest* button on a previously configured harvester.
* `HarvestSettingsController` AngularJS controller handles the button-click and issues an HTTP/Rest call with the details of the harvester that was requested to be triggered.
* The HTTP call is triggering the `org.fao.geonet.services.harvesting.Run` service which prepares a harvesting job via a call to `org.fao.geonet.services.harvesting.Util.Job`. The job contains information regarding the ID of the harvesting task to be executed and sent to `org.fao.geonet.services.harvesting.Util`.
* `org.fao.geonet.services.harvesting.Util` gets the newly submitted job and proceeds to execute it.
* Execution of the job triggers the `org.fao.geonet.kernel.harvest.HarvestManagerImpl.run()` method which in turn triggers a pre-registered job in Quartz for the specific harvester type. A quartz job listener (`HarversterJobListener`), registered during the initialisation of the application, provides contextual information to the job.
* According to the type of the data source/harvester an appropriate harvesting implementation is triggered, in our case that was `org.fao.geonet.kernel.harvest.harvester.oaipmh.OaiPmhHarvester.doHarvest()`.
* OAIPMH harvester (`org.fao.geonet.kernel.harvest.harvester.oaipmh.Harvester`) starts by collecting all the identifiers of the remote data source to be collected. This action only gets basic information of each identifier without the actual content (`ListIdentifiers` OAIPMH command, containing the actual identifier, a timestamp, and the dataset in which it belongs).
* Once all identifiers are collected `align()` method is called.
* `align()` starts by removing local UUIDs first which match the identifiers about to be harvested. *We understand this is to remove previously harvested, local records no longer existing in the remote datasource*.
* `align()` then starts a sequential loop through all collected identifiers and for every record it either updates an existing entry or creates a new one using respective methods in `org.fao.geonet.kernel.DataManager`. At the end of this loop a Lucene index update is forced.
* When adding a new entry, similarly to when updating an existing record, there are two main tasks taking place:
  * GeoServer's spatial indexing is updated via `org.fao.geonet.kernel.search.spatial.SpatialIndexWriter`. Spatial indexing update takes place by first removing any existing information for that particular identifier and the re-indexing the identifier with the newly provided information.
  * Lucene index is updated.

# Benchmarks
To benchmark harvesting performance a variety of OAIPMH datasources were selected from GISCs all around the world. The goal was to be able to collect a significant amount of data (>100000 records) while measuring the time it takes to collect them. The following figure presents our findings in the order these were collected:

[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/bm1.png]]

As it can be seen clearly, harvesting speed started to deteriorate rather quickly from 4-5 records per second to less than 1 record per second. For large dataset (e.g. Beijing) this resulted in harvesting times of over 19 hours.