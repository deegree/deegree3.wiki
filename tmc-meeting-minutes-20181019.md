# TMC Meeting Minutes 2018-10-19

(11:06) - Sie sind nun in #deegree  
(11:06) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(11:06) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(11:09) &lt;copierrj&gt;hi  
(11:09) &lt;tfr42&gt;Hi  
(11:09) &lt;StephanR&gt;Hi  
(11:09) &lt;tfr42&gt;sorry  
(11:09) &lt;tfr42&gt;just finished another telco  
(11:09) &lt;tfr42&gt;do we have a google talk link?  
(11:10) &lt;copierrj&gt;not yet  
(11:10) &lt;tfr42&gt;wait a second  
(11:10) &lt;tfr42&gt;https://hangouts.google.com/call/owDhvw3tuQcO9WZiP7GKAAEI  
(11:11) - dstenger joined  
(11:11) &lt;tfr42&gt;Agenda for today is?  
(11:12) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/914  
(11:15) &lt;tfr42&gt;Major blocking issue is the build on travis-ci  
(11:15) &lt;tfr42&gt;if time remains we can decide on PR  
(11:18) &lt;tfr42&gt;Regarding the #914 the Warning is: Could not transfer metadata org.postgresql:postgresql:9.4.1213-SNAPSHOT/maven-metadata.xml from/to apache-snapshots (https://repository.apache.org/snapshots/): Connect to repository.apache.org:443 [repository.apache.org/207.244.88.140] failed: Connection timed out (Connection timed out  
(11:24) &lt;StephanR&gt;Ther is also a timeout related setting for handling up/download travis cache that has ha 3 minute timeout see https://docs.travis-ci.com/user/caching/#setting-the-timeout  
(11:26) &lt;StephanR&gt;The cache order is described at https://docs.travis-ci.com/user/caching/#pull-request-builds-and-caches  
(11:34) &lt;tfr42&gt;I will run a SNAPSHOT Build on http://buildserver.deegree.org/job/deegree-3.4-master/  
(11:34) &lt;tfr42&gt;is running http://buildserver.deegree.org/job/deegree-3.4-master/158/  
(11:42) &lt;copierrj&gt;https://github.com/travis-ci/travis-ci/issues/10108  
(12:00) &lt;tfr42&gt; mvn -U dependency:analyze  
(12:00) &lt;tfr42&gt;,[INFO] --- maven-dependency-plugin:2.10:analyze (default-cli) @ deegree-core-geometry --- [WARNING] Used undeclared dependencies found: [WARNING]    java3d:vecmath:jar:1.5.2:compile [WARNING]    commons-io:commons-io:jar:2.4:compile [WARNING]    org.hamcrest:hamcrest-core:jar:1.3:test [WARNING]    xml-apis:xml-apis:jar:1.4.01:compile [WARNING]    org.slf4j:slf4j-api:jar:1.7.13:compile [WARNING]    org.deegree:deegree-core-commons:jar:  
(12:01) - dstenger quit (Ping timeout: 256 seconds)  
(12:02) - dstenger joined  
(12:03) &lt;copierrj&gt;https://docs.travis-ci.com/user/common-build-problems/#running-a-container-based-docker-image-locally  
(12:03) &lt;tfr42&gt;re-run jenkins job with the same maven version 3.5.2 as on travis-ci  
(12:03) &lt;tfr42&gt;http://buildserver.deegree.org/job/deegree-3.4-master/159/console  
(12:09) &lt;tfr42&gt;I will run the build on local docker env  
(12:10) &lt;tfr42&gt;and add a new build job on jenkins for PR 194  
(12:10) &lt;tfr42&gt;and post results  
(12:10) &lt;copierrj&gt;+1  
(12:11) &lt;StephanR&gt;+1  
(12:11) &lt;tfr42&gt;next tmc meeting  
(12:12) &lt;tfr42&gt;9 of Nov  
(12:12) &lt;copierrj&gt;+1  
(12:12) &lt;StephanR&gt;+1  
(12:12) &lt;tfr42&gt;11-12 ?  
(12:12) &lt;tfr42&gt;+1  
(12:12) &lt;StephanR&gt;+1  
(12:13) &lt;tfr42&gt;thanks  
(12:13) &lt;copierrj&gt;bye  
(12:13) &lt;StephanR&gt;bye  
