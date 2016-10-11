GeoNetwork version 3.2.0 released
=========================


### Table of Contents  

 Chapter | node
-------- | ---
 [New features](#new-fetures) |
||[1. WFS feature indexing](#1-wfs-feature-indexing-see-wfs-getfeature-harvesting)
||[2. A new REST API](#2-a-new-rest-api-beta-is-available)
|| [3. User feedback form](#3-user-feedback-form)
||[4. Editor / Associated resources](#4-editor--associated-resources-can-be-updated-without-the-advanced-view)
||[5.Editor / Filter contact directory ](#5-editor--filter-contact-directory-with-facets)
|| [6. Editor / XML](#6-editor--xml-view-provides-code-editing-with-syntax-highlighting-and-more-)
||[7. Directories](#7-directories-can-be-populated-from-catalog-content)
|| [8. Metadata import](#8-metadata-import-improved-import-by-url-import-multiple-files-at-once-better-error-reports)
|| [9. GeoServer version 2.9.0](#9-geoserver-updated-to-version-290)
|| [10. Added schema.org tags](#10-added-schemaorg-tags-for-better-indexing-by-search-engine)
|| [11. Angular upgrade ](#11-angular-upgrade-version)
[Removed features](#removed-features)|| 
___


> This release requires the use of Java 8

___
<h2>Version 3.2.0 </h2>
###New features

###1. WFS indexing feature (see WFS [GetFeature Harvesting](http://geonetwork-opensource.org/manuals/trunk/eng/users/user-guide/harvesting/harvesting-wfs-features.html#getfeature-harvester))

Index the data to improve search and data visualization.
All datasets described in metadata records and accessible through a download services (ie WFS) can be analyzed to improve search and data visualisation.

This feature states:

Metadata can be present in the tables of a relational databases, which are commonly used by many organisations. Putting an OGC Web Feature Service (WFS) over a relational database will allow metadata to be extracted via standard query mechanisms. This harvesting type allows the user to specify a GetFeature query and map information from the features to fragments of metadata that can be linked or copied into a template to create metadata records.



![my geonetwork catalogue - my organization](https://cloud.githubusercontent.com/assets/20535822/19185288/a0c3eaee-8c89-11e6-809f-4dc2a0cf2999.png)

[Unstable java.lang.Exception: Failed to request Solr at URL http://localhost:8984/solr/catalog_srv/select?rows=1&q=id:%22http:%2F%2Fdata.fao.org%2Fmaps%2Fwfs%23GEONETWORK%5C:basins_296%22&wt=json.]


###2. REST API (beta)
The documentation is available 
![restapi](https://cloud.githubusercontent.com/assets/20535822/19191737/5b4f8568-8cac-11e6-92f1-d2c3edf45ac6.png)


[RESt api ](http://localhost:8080/geonetwork/doc/api)
*requires system up and running



###3. User feedback form

![geonetwork catalogue - userfeedback](https://cloud.githubusercontent.com/assets/20535822/19185287/a0b18002-8c89-11e6-888c-ca0afc062dec.png)

![userfeedbackbtn](https://cloud.githubusercontent.com/assets/20535822/19185296/a0e5ece8-8c89-11e6-9f82-9e5a36f76db1.png)

![userfeedback](https://cloud.githubusercontent.com/assets/20535822/19185366/f967e646-8c89-11e6-83ef-d66aa9d4ef21.png)


###4. Editor / Associated resources can be updated without the advanced view


Better handle actions made in the main form with the associated resources.

Online source
Delete uploaded file should drop the file in the metadata folder
Protocol changes
Thumbnails
Delete an uploaded image

![edit_record](https://cloud.githubusercontent.com/assets/20535822/19185286/a097f93e-8c89-11e6-857b-5308c638d7f9.png)


###5. Editor / Filter contact directory with facets

![point of contact settings](https://cloud.githubusercontent.com/assets/20535822/19184853/b90126fa-8c87-11e6-8804-773b4d512cc1.png)




###6. Editor / XML view provides code editing with syntax highlighting and more, ...

![highligtedxmlcode](https://cloud.githubusercontent.com/assets/20535822/19185290/a0c76156-8c89-11e6-8c6e-b8676e40cce4.png)



###7. Directories can be populated from catalog content





###8. Metadata import improved (import by URL, import multiple files at once, better error reports)


![online resource link](https://cloud.githubusercontent.com/assets/20535822/19184843/a7fe67be-8c87-11e6-9f46-f3c715fc5111.png)

![upload file from url](https://cloud.githubusercontent.com/assets/20535822/19185294/a0def366-8c89-11e6-9870-46d92ece6b65.png)

###9. GeoServer updated to version 2.9.0

  Release Notes - GeoServer - [Version 2.9.0](http://geoserver.org/release/2.9.0/)
<h3>        Bug fixes :
</h3>
<ul>
<li>[<a href='https://osgeo-org.atlassian.net/browse/GEOS-6146'>GEOS-6146</a>] -         Cleanup release data directory configuration
</li>
<li>[<a href='https://osgeo-org.atlassian.net/browse/GEOS-7500'>GEOS-7500</a>] -         ImageMosaic creation/update very slow when database has many tables
</li>
<li>[<a href='https://osgeo-org.atlassian.net/browse/GEOS-7513'>GEOS-7513</a>] -         Demo Request page testing
</li>
<li>[<a href='https://osgeo-org.atlassian.net/browse/GEOS-7539'>GEOS-7539</a>] -         geoserver 2.9RC1 does not start with imagemap extension installed
</li>
<li>[<a href='https://osgeo-org.atlassian.net/browse/GEOS-7544'>GEOS-7544</a>] -         Importer FileData use of Resource (rather than File)
</li>
<li>[<a href='https://osgeo-org.atlassian.net/browse/GEOS-7549'>GEOS-7549</a>] -         XSS: Reflected Cross Site Script Vulnerability
</li>
<li>[<a href='https://osgeo-org.atlassian.net/browse/GEOS-7554'>GEOS-7554</a>] -         GeoServer 2.9 may not start if native JAI is installed in the JDK/JRE
</li>
</ul>
<h3>        Improvement :
</h3>
<ul>
<li>[<a href='https://osgeo-org.atlassian.net/browse/GEOS-4585'>GEOS-4585</a>] -         REST API for Module Status (alternative to more parsable status page)
</li>
<li>[<a href='https://osgeo-org.atlassian.net/browse/GEOS-7234'>GEOS-7234</a>] -         Update documentation about Java versions
</li>
</ul>


###10. Added schema.org tags for better indexing by search engine


###11. Angular upgrade version
Angular version upgrated from 1.3.4 to 1.5.2 <br/>See more [here](https://docs.angularjs.org/guide/migration)

###Removed features:
ExtJS user interface removed

Z39.50 server removed (SRU support still available)

and more 
see 3.2.0 
[issues](https://github.com/geonetwork/core-geonetwork/issues?q=is%3Aissue+milestone%3A3.2.0+is%3Aclosed) and
[pull requests](https://github.com/geonetwork/core-geonetwork/pulls?q=milestone%3A3.2.0+is%3Aclosed+is%3Apr) for full details.