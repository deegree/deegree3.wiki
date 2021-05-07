This page gives you an overview to deegree's infrastructure

# Servers
At the moment there is one server provided and sponsored by [FOSSGIS e.v, Germany](https://www.fossgis.de), domain owned by [Open Source Geospatial Foundation](https://www.osgeo.org) for the usage of the deegree project hosting:
 * online demos: The services are available through the links provides on the [demo overview site](https://www.deegree.org/demo).
 * OGC reference implementation: An instance of [deegree webservices](https://cite.deegree.org/deegree-webservices-3.4.12/) with the configuration used to pass OGC compliance tests. See [OGC website](https://www.ogc.org/resource/products?display_opt=2) for further information about the [OGC reference implementation](https://github.com/opengeospatial/cite/wiki/Reference-Implementations).
 * build server: On this server nightly builds and releases are built on a [Jenkins CI server](https://buildserver.deegree.org).
 * web server: The web server hosts several resources: documentation, schemas and API documentation.
 * artifact repository: [Sonatype Nexus OSS artifact repository](https://repo.deegree.org) providing all deegree releases and dependencies to build deegree.

Further information in section [Server operated by deegree project](#server-operated-by-deegree-project) below.

The TMC members are keeping access information to the server in a shared password safe. Further information about the server is available in the [FOSSGIS wiki](https://www.fossgis.de/wiki/IT-Technik) and the [request for funding (German only)](https://www.fossgis.de/wiki/Förderanträge/deegree_org_hosting).

# Services
## GitHub
 * **web site**: The deegree [website](https://www.deegree.org) ist hosted on GitHub Pages. DNS entries are maintained by [OSGeo SAC group](https://wiki.osgeo.org/wiki/SAC).
 * **issue tracker**: The [issue tracker](https://github.com/deegree/deegree3/issues) is hosted at GitHub. It provides access to bugs and feature requests. You can view bugs and feature requests and create new ones.
 * **source code repository**: The [git repository](https://github.com/deegree/deegree3/) is hosted at GitHub.
## Server operated by deegree project:
 * **demo services**: The deegree project hosts demo services of the latest stable release. These can be found through the [demo overview site](https://www.deegree.org/demo).
 * **OGC reference implementation**: Hosted at [https://cite.deegree.org](https://cite.deegree.org/) alias [https://ogcri.deegree.org](https://ogcri.deegree.org/). The Endpoint URL's can be found in the [OGC Reference Implementation Wiki](https://github.com/opengeospatial/cite/wiki/Reference-Implementations).
 * **build service**: The Jenkins build server is responsible for creating nightly builds and release builds and uploading them to the repository. On the [overview page](https://buildserver.deegree.org) you can see the current status of the builds.
 * **repository**: The [Nexus repository server](https://repo.deegree.org) (aliases are nexus and nexus3) grants easy access to all deegree release and snapshot artifacts build by the build server.
 * **documentation**: the [deegree documentation](https://www.deegree.org/documentation) is provided by this service. 
 * **apidoc**: through the [apidoc server](https://apidoc.deegree.org) you can access API documentation of a lot of recent deegree versions.
 * **schemas**: through the [schema server](https://schemas.deegree.org) the deegree project provides a large number of schemas used by the deegree services.
 * **wiki**: The old [deegree wiki](https://wiki.deegree.org) is still available. You can find various documentation about older deegree version in this wiki. As in most wikis some pages are outdated, others still very helpful.