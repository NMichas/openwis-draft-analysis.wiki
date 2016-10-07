

 GeoNetwork 3.2.0 released

Version 3.2.0
New requirements
This release requires the use of Java 8, and is compatible with both Oracle JDK and Open JDK.

New features

1) WFS feature indexing (see WFS GetFeature Harvesting)

Index the data to improve search and data visualization.
All datasets described in metadata records and accessible through a download services (ie WFS) can be analyzed to improve search and data visualisation.

This proposal add:

Workers to analyze WFS datasets
Enhance the mapviewer to easily browse datasets
Monitoring interface to trigger analysis



2) A new REST API (beta) is available.
The documentation is available http://localhost:8080/geonetwork/doc/api



3) User feedback form


4)Editor / Associated resources can be updated without the advanced view


Better handle actions made in the main form with the associated resources.

Online source
Delete uploaded file should drop the file in the metadata folder
Protocol changes
Thumbnails
Delete an uploaded image



5) Editor / Filter contact directory with facets




6) Editor / XML view provides code editing with syntax highlighting and more, ...




7)Directories can be populated from catalog content

8)Metadata import improved (import by URL, import multiple files at once, better error reports)

9)GeoServer updated to version 2.9.0

10) Added schema.org tags for better indexing by search engine

******Removed features:
ExtJS user interface removed
Z39.50 server removed (SRU support still available)
and more ... see 3.2.0 issues and pull requests for full details.
