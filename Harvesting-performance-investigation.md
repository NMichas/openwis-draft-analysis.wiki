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
## Embedded Jetty / H2 db / local shapefile / Live HTTP harvesting
To benchmark harvesting performance a variety of OAIPMH datasources were selected from GISCs all around the world. The goal was to be able to collect a significant amount of data (>100000 records) while measuring the time it takes to collect them. All harvesting tasks were executed in isolation (i.e. no other harvesting task was running). The following figure presents our findings in the order these were collected:

[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/bm1.png]]

As it can be seen clearly, harvesting speed started to deteriorate rather quickly from 4-5 records per second to less than 1 record per second. For large dataset (e.g. Beijing) this resulted in harvesting times of over 19 hours. It should be noted that due to the underlying Quartz scheduler, multiple jobs can be executed in parallel, however each harvesting task is internally executed sequentially (e.g. each record is fetched and indexed one after the other). The sequential indexing of records was also apparent in the low CPU utilisation during execution of harvesting tasks which never spiked to more than 10-12%.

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

## Embedded Jetty / PostGIS db / Live HTTP harvesting
Since the disk-based shapefile was causing a considerable delay during indexing, we decided to setup the system with a PostGIS database. Here are the steps to replicate this setup:

Create the database:
```
psql -c "CREATE USER admin WITH PASSWORD 'gnos';"
psql -c "CREATE DATABASE geonetwork WITH OWNER = admin ENCODING 'UTF8';"
psql -d geonetwork -c "CREATE EXTENSION postgis;"
```

Change `core-geonetwork/web/src/main/webapp/WEB-INF/config-node/srv.xml`:
```
Comment out: <import resource="../config-db/h2.xml"/>
Uncomment: <import resource="../config-db/postgres.xml"/>
```

Change `core-geonetwork/web/src/main/webapp/WEB-INF/config-db/jdbc.properties` (this is fixed in latest 3.0.5-SNAPSHOT):
```
jdbc.port=5432
```

Change `core-geonetwork/web/src/main/webapp/WEB-INF/config-db/postgres.xml`:
```
<beans xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       default-lazy-init="true"
       xmlns="http://www.springframework.org/schema/beans"
       xsi:schemaLocation="
		http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
  <import resource="defaultJdbcDataSource.xml"/>
  <import resource="postgis-alternate-datasource.xml" /> 

  <bean id="jpaVendorAdapterDatabaseParam" class="java.lang.String">
    <constructor-arg value="POSTGRESQL"/>
  </bean>

  <bean id="jdbcDriverClassName" class="java.lang.String">
    <constructor-arg value="org.postgis.DriverWrapper"/>
  </bean>

  <bean id="jdbcURL" class="java.lang.String">
    <constructor-arg value="jdbc:postgresql_postGIS://${jdbc.host}:${jdbc.port}/${jdbc.database}"/>
  </bean>
</beans>
```

With the above setup in place we re-executed some of the harvesting tasks:
[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/bm3.png]]  

As it can be seen performance was slightly better but still nothing considerably better. Since maintenance of the disk-based shapefile was not an issue anymore, we focused our search in the actual HTTP fetching of data. It seems that fast remote servers serve replies in the range of 150-200msec whereas slower ones tend to need 1sec to reply. Taking into account the sequential nature of harvesting it becomes apparent that this causes severe delays when harvesting large data sources. For example, to harvest a remote source with 30K records at an average rate of 800msec per HTTP request takes close to 7 hours irrespectively of how *well* the system is configured.

## Embedded Jetty / PostGIS db / Filesystem-based harvesting
For our next round of testing we wanted to eliminate the delay introduced by live fetching of data, so we installed [jOAI](http://www.dlese.org/oai/) and manually fetched all data:
[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/jOAI_Harvester_Setup_and_Status.png]]  

With the above setup we fetched locally on disk approximate 140K records as XML files and setup individual GeoNetwork directory-based harvesters for each source:
[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/bm4.png]]  

The results this time were very satisfying reaching speeds of 40 records/sec. This benchmark made obvious that eliminating network latency GeoNetwork can index data very quickly when this is fetched from disk:
[[https://github.com/nmichas/openwis-draft-analysis/blob/master/img/Harvesting-performance-investigation/bm5.png]]  
*The spikes on the filesystem indexing seem to be caused by PostGIS optimising indexing of previously imported records.*

# Conclusions
1. Not Lucene nor the embedded H2 database seem to cause a performance issue with the ~100K records set we have used during the test. The system was performing adequately in all relevant tests (browse, search, etc).
2. Harvesting performance is heavily affected by the underlying database. This is due to the fact that all other than PostGIS databases do not support spatial indexing, so disk-based shapefiles should be kept up to date. This causes a lot of delay, especially when the number of records go beyond a few thousands.
3. Although harvesting jobs can be executed in parallel, each individual harvesting job is fetching and indexing records in a sequential manner. When this is combined with live fetching of data from remote data sources introduces some very long-running harvesting jobs.
4. File-based harvesting is pretty fast reaching rates of 40 records/sec.
