# OGC reference implementation badges

* deegree webservices 3.6.7
  * Overview: https://portal.ogc.org/public_ogc/compliance/product.php?pid=1849
  * Badge: https://portal.ogc.org/public_ogc/compliance/srv_ogc_compliance_badge2.php?id=42&pid=1849
* deegree ogcapi 2.0.4
  * Overview: https://portal.ogc.org/public_ogc/compliance/product.php?pid=1850
  * Badge: https://portal.ogc.org/public_ogc/compliance/srv_ogc_compliance_badge2.php?id=42&pid=1850

# Test results of reference implementation

## deegree webservices 3.6.7

* Date of test execution: 2026-05-05
* deegree webservices webapp: [deegree-webservices-3.6.7.war](https://repo.deegree.org/content/repositories/public/org/deegree/deegree-webservices/3.6.7/deegree-webservices-3.6.7.war)
* deegree workspace: [deegree-workspace-ogcri](https://github.com/deegree/deegree-workspaces/tree/main/deegree-workspace-ogcri)
* TEAM Engine 5.6.1: https://cite.ogc.org/teamengine/

| OGC specification | Version of test suite | URL of tested instance                                                                                                              | Used parameters                                                                                                            | Results                                                          |
|-------------------|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| WMS 1.3.0         | 1.30                  | https://cite.deegree.org/deegree-webservices-3.6.7/services/wms130?service=WMS&request=GetCapabilities                              | _**UpdateSequence Values**_: automatic; _**Options**_: BASIC, QUERYABLE                                                    | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0150 |
| WMS 1.1.1         | 1.22                  | https://cite.deegree.org/deegree-webservices-3.6.7/services/wms111?service=WMS&request=GetCapabilities                              | _**UpdateSequence Values**_: automatic; _**Certification Profile**_: QUERYABLE; _**BoundingBox Constraints**_: EITHER      | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0151 |
| WFS 2.0.0         | 1.40                  | https://cite.deegree.org/deegree-webservices-3.6.7/services/wfs200?service=WFS&request=GetCapabilities                              | -                                                                                                                          | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0152 |
| WFS 1.1.0         | 1.36                  | https://cite.deegree.org/deegree-webservices-3.6.7/services/wfs110?service=WFS&request=GetCapabilities                              | _**Supported conformance classes**_: Basic, Transaction, Locking; _**GML Simple Features (GMLSF) compliance level**_: SF-0 | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0153 |
| WFS 1.0.0         | 1.13                  | https://cite.deegree.org/deegree-webservices-3.6.7/services/wfs100?service=WFS&request=GetCapabilities                              | _**Optional tests**_: Enable tests with multiple namespaces                                                                | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0154 |
| GML 3.2.1         | 1.31                  | https://cite.deegree.org/deegree-webservices-3.6.7/services/gml321?service=WFS&request=GetFeature&Version=2.0.0&typenames=app:Autos | -                                                                                                                          | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0155 |
| WMTS 1.0.0        | 1.5                   | https://cite.deegree.org/deegree-webservices-3.6.7/services/wmts100?service=WMTS&request=GetCapabilities                            | -                                                                                                                          | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0157 |

## deegree ogcapi 2.0.4

* Date of test execution: 2025-04-16
* deegree ogcapi webapp: [deegree-ogcapi-webapp-all-2.0.4.war](https://repo.deegree.org/content/repositories/public/org/deegree/deegree-ogcapi-webapp-all/2.0.4/deegree-ogcapi-webapp-all-2.0.4.war)
* deegree workspace: [ogcapi-workspace](https://github.com/deegree/deegree-workspaces/tree/main/ogcapi-workspace)
* TEAM Engine 5.6.1: https://cite.ogc.org/teamengine/

| OGC specification      | Version of test suite | URL of tested instance                                                 | Used parameters                                     | Results                                                          |
|------------------------|-----------------------|------------------------------------------------------------------------|-----------------------------------------------------|------------------------------------------------------------------|
| OGC API - Features 1.0 | 1.6                   | https://cite.deegree.org/deegree-ogcapi-2.0.4/datasets/kitaeinrichtung | _**Number of tested collections**_: All collections | https://cite.ogc.org/teamengine/viewSessionLog.jsp?session=s0156 |