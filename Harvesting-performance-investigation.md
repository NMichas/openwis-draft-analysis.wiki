# About this investigation
While testing the harvesting performance of GeoNetwork v4 (3.1.0-SNAPSHOT 991048eb763a39ba3cf4cf4d88d23f19e391ea1b) it was observed that harvesting speed was significantly impacted the more data was accumulated. Since the mechanics of how harvesting takes place in GeoNetwork was largely unknown to our team, we decided to analyse the source code, produce benchmarks and profile the source code. The results of this analysis follows.

## Notes   
1. To reduce preparation time we have used the "all embedded" version of GeoNetwork (e.g. `mvn jetty:run`). This is, obviously, the worst possible setup in terms of performance, however we were not so much interested in absolute times but rather in how such times get affected by the total number of records.
2. All tests were performed on modern hardware: macOS 10.11.6 (El Capitan), 2.5GHz i7 CPU, 1600MHz DDR3 RAM, SSD. Jetty was started as `MAVEN_OPTS="-Xmx4g -Dh2.maxCompactTime=300000" mvn -o jetty:run`.

# Code walkthrough
The following figure presents an overview of the calls sequence in the source code during harvesting:

