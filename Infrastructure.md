This page gives you an overview to deegree's infrastructure

# Servers
At the moment there is one server provided by [FOSSGIS e.v, Germany](http://www.fossgis.de), domain owned by [Open Source Geospatial Foundation](http://www.osgeo.org) for the usage of the deegree project hosting:
 * Online Demos: The services are available through the links provides on the [demo overview site](http://www.deegree.org/demo).
 * build server: On this server nightly builds and releases are built on a [Jenkins CI server](http://buildserver.deegree.org).
 * web server: The web server hosts several ressources: [artifact repository](http://repo.deegree.org), downloads, documentation, schemas and API documentation.

The TMC members are keeping access information to the server in a shared password safe. Further information about the server is available in the [FOSSGIS wiki](https://www.fossgis.de/wiki/IT-Technik).

# Services
## GitHub
 * **web site**: The deegree [website](https://www.deegree.org) ist hosted on GitHub Pages. DNS entries are maintained by OSGeo SAC group.
 * **issue tracker**: The [issue tracker](https://github.com/deegree/deegree3/issues) is hosted at GitHub. It provides access to bugs and feature requests. You can view bugs and feature requests and create new ones.
 * ** source code repository**: The [git repository](https://github.com/deegree/deegree3/) is hosted at GitHub.
## Server operated by deegree project:
 * **demo services**: The deegree project hosts demo services of the latest stable release and the latest pre-release. These can be found through the [demo overview site](http://www.deegree.org/demo).
 * **OGC reference implementation**: Hosted at [http://cite.deegree.org](http://cite.deegree.org/). The Endpoint URL's can be found in the [OGC Reference Implementation Wiki](https://github.com/opengeospatial/cite/wiki/Reference-Implementations).
 * **build service**: The Jenkins build server is responsible for creating nightly builds and release builds and uploading them to the repository. On the [overview page](http://buildserver.deegree.org) you can see the current status of the builds.
 * **repository**: The [nexus repository server](http://repo.deegree.org) grants easy access to the maven artifacts build by the build server.
 * **documentation**: the [deegree documentation](http://www.deegree.org/documentation) is provided by this service. 
 * **download**: the [download archives](http://www.deegree.org/download) are available there.
 * **apidoc**: through the [apidoc server](http://apidoc.deegree.org) you can access api documentation of a lot of recent deegree versions.
 * **schemas**: through the [schema server](http://schemas.deegree.org) the deegree project provides a large number of schemas used by the deegree services.
 * **wiki**: The old [deegree wiki](http://wiki.deegree.org) is still running. You can find various documentation about older deegree version in this wiki. As in most wikis some pages are outdated, others still very helpful.