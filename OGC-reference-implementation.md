# OGC reference implementation badges

* deegree webservices v3.5
  * Overview: https://www.ogc.org/resources/product-details/?pid=1779
  * Badge: https://portal.ogc.org/public_ogc/compliance/srv_ogc_compliance_badge2.php?id=42&pid=1779
* deegree OGC API v1.3
  * Overview: https://www.ogc.org/resources/product-details/?pid=1736
  * Badge: https://portal.ogc.org/public_ogc/compliance/srv_ogc_compliance_badge2.php?id=42&pid=1736

# Test results of current reference imlementation

## deegree webservices v3.5.6

* Date of test execution: 2024-03-22
* deegree webservices webapp: [​deegree-webservices-3.5.6.war](https://repo.deegree.org/content/repositories/public/org/deegree/deegree-webservices/3.5.6/deegree-webservices-3.5.6.war)
* deegree workspace: [​deegree-workspace-ogcri](https://github.com/deegree/deegree-workspaces/tree/main/deegree-workspace-ogcri)
* TEAM Engine 5.6.1: ​https://cite.ogc.org/teamengine/

| OGC specification | Version of test suite | URL of tested instance                                                                                                              | Used parameters                                                                                                    | Results                                                          |
|-------------------|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| WMS 1.3.0         | 1.30                  | https://cite.deegree.org/deegree-webservices-3.5.6/services/wms130?service=WMS&request=GetCapabilities                              | _**UpdateSequence Values**_: automatic; _**Options**_: BASIC, QUERYABLE                                                    | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0118 |
| WMS 1.1.0         | 1.22                  | https://cite.deegree.org/deegree-webservices-3.5.6/services/wms111?service=WMS&request=GetCapabilities                              | _**UpdateSequence Values**_: automatic; _**Certification Profile**_: QUERYABLE; _**BoundingBox Constraints**_: EITHER          | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0128 |
| WFS 2.0.0         | 1.40                  | https://cite.deegree.org/deegree-webservices-3.5.6/services/wfs200?service=WMS&request=GetCapabilities                              | -                                                                                                                  | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0129 |
| WFS 1.1.0         | 1.36                  | https://cite.deegree.org/deegree-webservices-3.5.6/services/wfs110?service=WMS&request=GetCapabilities                              | _**Supported conformance classes**_: Basic, Transaction, Locking; _**GML Simple Features (GMLSF) compliance level**_: SF-0 | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0124 |
| WFS 1.0.0         | 1.13                  | https://cite.deegree.org/deegree-webservices-3.5.6/services/wfs100?service=WMS&request=GetCapabilities                              | _**Optional tests**_: Enable tests with multiple namespaces                                                            | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0122 |
| GML 3.2.1         | 1.31                  | https://cite.deegree.org/deegree-webservices-3.5.6/services/gml321?service=WFS&request=GetFeature&Version=2.0.0&typenames=app:Autos | -                                                                                                                  | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0125 |
| WMTS 1.0.0        | 1.5                   | https://cite.deegree.org/deegree-webservices-3.5.6/services/wmts100?service=WMS&request=GetCapabilities                             | -                                                                                                                  | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0127 |

## deegree OGC API v1.3

* Date of test execution: 2024-04-25
* deegree OGC API webapp: [​deegree-ogcapi-1.3-SNAPSHOT.war](https://repo.deegree.org/service/rest/v1/search/assets/download?repository=deegree-ogcapi-snapshots&maven.groupId=org.deegree&maven.artifactId=deegree-ogcapi-webapp-postgres&maven.extension=war&maven.baseVersion=1.3-SNAPSHOT&sort=version)
* deegree workspace: [​ogcapi-workspace](https://github.com/deegree/deegree-workspaces/tree/main/ogcapi-workspace)
* TEAM Engine 5.6.1: ​https://cite.ogc.org/teamengine/

| OGC specification      | Version of test suite | URL of tested instance                                               | Used parameters                                 | Results                                                          |
|------------------------|-----------------------|----------------------------------------------------------------------|-------------------------------------------------|------------------------------------------------------------------|
| OGC API - Features 1.0 | 1.6                   | https://cite.deegree.org/deegree-ogcapi-1.3/datasets/kitaeinrichtung | _**Number of tested collections**_: All collections | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0130 |

# Test results of older reference implementations

Please copy here content of _**Test results of current reference imlementation**_ when compliance renewal is executed.