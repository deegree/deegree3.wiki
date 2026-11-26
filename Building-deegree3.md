This page describes how to build deegree3 from the command line.

# System requirements

* Compatible JDK 17 ([OpenJDK 17](https://adoptium.net/de/temurin/releases/?package=jdk&version=17))
* [Apache Maven 3.10.0 or higher](http://maven.apache.org)
* [Git 2.40.1 or higher](https://git-scm.com/)

# Cloning the deegree3 repository

First, you will need to clone the deegree3 repository. On the command line, change to a suitable directory and enter:

```bash
git clone git://github.com/deegree/deegree3.git
```

You'll probably want to [fork](https://help.github.com/articles/fork-a-repo) the deegree3 repository and clone your fork instead (just replace the deegree part with your GitHub username).

# Choosing the version to build

Now, change to the ``deegree3`` directory and check out the version that you want to build, e.g.

```bash
git checkout main
```

**Hint:** Use ``git checkout 3.5-main`` to get the latest 3.5.x version using **Java 11**. Use ``git checkout 3.4-main`` to get the latest 3.4.x version using **Java 8**. Or use ``git tag`` to find out all tags (versions) that can be checked out. The following command shows the list of all tags:

```bash
git tag | grep "^deegree-[0-9].*\|^[0-9]." | sort
```

Pick a tag and enter:
```bash
git checkout tags/deegree-3.5.0
```

# Invoking Maven

Invoke Maven to start the build process:

```bash
mvn install
```
or using the Maven wrapper:

```bash
./mvnw install
```

This will build deegree-webservices and all dependent deegree3 modules. You can find the deegree-webservices artifacts in ``deegree-services/deegree-webservices/target``.

*Hint:* Starting with deegree 3.6.16 the Maven build uses [Maven remote repository filtering (RRF)](https://maven.apache.org/resolver/remote-repository-filtering.html). So, if you encounter any build issue where a dependency or plugin artifact can not be downloaded or found in the repositories, inspect the configuration in the `.mvn` sub-directory (see PR https://github.com/deegree/deegree3/pull/2063 for more information). You may disable the filtering by setting it to `-Daether.remoteRepositoryFilter.prefixes=false`.

# List of Maven profiles

There are several Maven profiles available to modify the build process, e.g. use

```bash
mvn install -P oracle,handbook
```

to enable support for Oracle Spatial and build the user handbook.

Here's a full list of available Maven profiles:

* handbook: builds the deegree webservices handbook
* integration-tests: runs integration tests (these take a couple of minutes)
* oracle: builds the Oracle SQL dialect

To show all available profiles use
```bash
mvn help:all-profiles | grep 'Profile Id' | sort -u
```

# Running integration tests

In order to check if your code changes compile correctly and do not break any existing functionality, perform a clean build and run the integrations tests:

```bash
mvn clean install -P integration-tests
```

Read more about integration test in our [test practices](Test-Practices) wiki page.

# Building API documentation with JavaDoc

To build the API documentation run:
```bash
export MAVEN_OPTS="-Xmx2g" (Linux/Mac)
SET MAVEN_OPTS="-Xmx2g" (Windows)
mvn javadoc:javadoc
# or to build the complete Maven site:
mvn site 
```
To deploy the site use:
```bash
mvn site-deploy
```

# How to setup your IDE

Proceed with [setting up deegree local working copy in your IDE](Setting-up-deegree3-in-your-IDE).