# About this investigation
While testing the harvesting performance of GeoNetwork v4 (3.1.0-SNAPSHOT 991048eb763a39ba3cf4cf4d88d23f19e391ea1b) it was observed that harvesting speed was significantly impacted the more data was accumulated. Since the mechanics of how harvesting takes place in GeoNetwork was largely unknown to our team, we decided to analyse the source code, produce benchmarks and profile the source code. The results of this analysis follows.

## Notes   
1. All tests were performed on modern hardware: macOS 10.11.6 (El Capitan), 2.5GHz i7 CPU, 1600MHz DDR3 RAM, SSD HD, Oracle JDK 1.8.0_102-b14. Jetty was started with `MAVEN_OPTS="-Xmx4g -Dh2.maxCompactTime=300000" mvn -o jetty:run`.
2. During our tests we were only interested in OAI-MPH harvesting.
3. Most of the test (unless explicitly stated) fetch live data, so network latency and remote server availability/status severely affects harvesting performance. However, the main point of this analysis was not to establish maximums but rather to investigate whether harvesting performance deteriorates the more results we harvest.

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
  * The spatial indexing is updated via `org.fao.geonet.kernel.search.spatial.SpatialIndexWriter`. Spatial indexing update takes place by first removing any existing information for that particular identifier and the re-indexing the identifier with the newly provided information. In case a compatible database is used (PostGIS is mentioned as an option) the shapefile of the index is maintained in the database, otherwise a disk-based shapefile is maintained.
  * Lucene index is updated.

# Benchmarks
## Embedded Jetty / H2 db / local shapefile
To benchmark harvesting performance a variety of OAIPMH datasources were selected from GISCs all around the world. The goal was to be able to collect a significant amount of data (>100000 records) while measuring the time it takes to collect them. All harvesting tasks were executed in isolation (i.e. no other harvesting task was running). The following figure presents our findings in the order these were collected:

[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/bm1.png]]

As it can be seen clearly, harvesting speed started to deteriorate rather quickly from 4-5 records per second to less than 1 record per second. For large dataset (e.g. Beijing) this resulted in harvesting times of over 19 hours. It should be noted that due to the underlying Quartz scheduler, multiple jobs can be executed in parallel, however several locks (in the form of Java's [ReentrantLock](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/locks/ReentrantLock.html)) may not allow the host to use its full processing power.

The sequential indexing of records, as described above, was also apparent in the low CPU utilisation during execution of harvesting tasks which never spiked to more than 10-12%.

### Profiling
At this point it was apparent harvesting was not performing well in our setup, so we wanted to see where the hotspots were. We decided to re-execute a few harvesting tasks (having removed/cleaned relevant records from the system) while monitoring the system with a profiling tool ([JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html) 9.2 was used).

The first, high-level view from the profiler indicates that the vast majority of CPU cycles in spent while executing the Quartz job. That was normal and expected:  
[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/p1.png]]

We then wanted to examine the distribution of CPU cycles inside the indexing task of the Quartz job:  
[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/p2.png]]  
Once more, the distribution seemed normal with the vast majority (96.7%) of CPU cycles being consumed by data indexing whereas a small (2+%) percentage was utilised for peripheral tasks (mapping UUIDs, groups, etc.).

The next step was to examine closely `org.fao.geonet.kernel.harvest.harvester.oaipmh.Harvester.addMetada()` down to the actual calls of `org.fao.geonet.kernel.search.SearchManager.index()`:  
[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/p3.png]]  
At this point, it became apparent that the major hotspot negatively affecting harvesting speed was the update of the spatial indexes (marker 1). In contrary to our expectations, Lucene and particularly the embedded H2 database were not causing the slightest problem as they were both utilising a total of no more than 1% of CPU cycles during indexing (markers 2 & 3).

To complete the profiling session we wanted to see exactly where those CPU cycles were consuming while updating spatial indexes:  
[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/p4.png]]  
This was inline to the code walkthrough before, since deleting and re-indexing share the CPU cycles.

To verify the findings of the profiling session, we proceeded in disabling spatial indexing in GeoNetwork's source code and re-executed a few harvesting tasks (still on the >115K records system):  
[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/bm2.png]]  
As expected, harvesting performance significantly increased.

# Conclusions and steps forward
1. Because of the "all embedded" version of GeoNetwork that has been used in tests we were expecting performance to be affected by H2. That was not the case as H2 performed well during tests.
2. Although Lucene is used in environments where millions of documents are indexed, it is difficult to scale it in particular when indexing XML-based documents. Lucene, also, performed well during tests with ~115K metadata.
3. While examining the source code, the sequential looping through records seemed problematic as it did not allow the system to utilise its full processing power. As discovered in the profiling session though, this does not seem to be able to cause a problem as indexing with Lucene works very fast.
4. Because of the above findings, creating a standalone proof-of-concept to check the performance gains by parallel indexing in Lucene does not seem necessary.
5. GeoServer was the component that affected the performance of the indexing. There are several future directions here:
  * Could GeoServe batch update? Could records be added or updated without having to go through a remove/re-add cycle? This would probably require vast changes in GeoNetwork to support parallel indexing.
  * Are the futures provided by the spatial indexes relevant to OpenWIS? If not, we could simply bypass this step during harvesting (most probably though these features are needed as they pertain to the maps being displayed as well as in the bounding boxes in search).
  * Instead of using the embedded GeoServer, install a separate GeoServer and configure GeoNetwork to use it. The separate GeoServer could (?) be installed/tuned to provide better performance. During such test, it is also suggested to use an external database too instead of the embedded H2.