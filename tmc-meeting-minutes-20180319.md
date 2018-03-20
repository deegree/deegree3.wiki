# TMC Meeting Minutes 2018-03-19 
## OSGeo Code Sprint 2018 - Bonn BaseCamp

(10:03) - Sie sind nun in #deegree  
(10:03) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(10:03) - Das Topic wurde von jmays am 10.11.2010 um 15:03:31 Uhr gesetzt  
(10:09) - tfr42 joined  
(10:09) &lt;tfr42&gt;Agenda for today  
(10:10) &lt;tfr42&gt;Wiki page with our agenda for today  
(10:10) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/2018-OSGeo-CodeSprint  
(10:38) - tfr42 quit (Ping timeout: 260 seconds)  
(12:30) - tfr42 joined  
(12:30) &lt;tfr42&gt;PostGIS JDBC Driver https://jdbc.postgresql.org  
(12:30) &lt;tfr42&gt;PostgreSQL Driver https://jdbc.postgresql.org  
(12:34) &lt;tfr42&gt;PostGIS Version 2.2.1  see in https://github.com/postgis/postgis-java/tree/master/jdbc  
(12:34) &lt;tfr42&gt;https://github.com/postgis/postgis-java/commits/master/jdbc/pom.xml  
(12:36) - dstenger joined  
(13:47) ~ Verbindung getrennt  
(13:48) ~ Verbinden...  OK  
(13:48) - Sie sind nun in #deegree  
(13:48) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(13:48) - Das Topic wurde von jmays am 10.11.2010 um 15:03:31 Uhr gesetzt  
(14:03) - dstenger quit (Ping timeout: 260 seconds)  
(14:29) - lyn joined  
(14:30) - lyn hat sich zu Guest87949 umbenannt  
(14:41) &lt;Guest87949&gt;https://gist.github.com/lgoltz/d70d4a8d772a0019b78d076025f3d337  
(14:46) - tfr42 joined  
(14:46) &lt;Guest87949&gt;https://gist.github.com/lgoltz/d70d4a8d772a0019b78d076025f3d337  
(15:11) &lt;tfr42&gt;Issue for contact data in service metadata - https://github.com/deegree/deegree3/issues/609  
(15:15) &lt;tfr42&gt;working branch https://github.com/deegree/deegree3/tree/updateDeveloper-609  
(15:27) &lt;tfr42&gt;Error in javadoc http://buildserver.deegree.org/job/deegree-3.4-site/44/console  
(17:38) - dstenger joined  
(18:02) &lt;StephanR2&gt;https://maven.apache.org/plugins/maven-site-plugin/examples/configuring-reports.html  
(18:42) - lyn_ joined  
(18:42) - tfr42 joined  
(18:42) &lt;tfr42&gt;hello  
(18:43) &lt;StephanR2&gt;Hi  
(18:43) &lt;lyn_&gt;https://github.com/deegree/deegree3/pull/893  
(18:44) &lt;tfr42&gt;+1  
(18:44) &lt;StephanR2&gt;+1  
(18:44) &lt;dstenger&gt;+1  
(18:44) &lt;lyn_&gt;+1  
(18:44) &lt;StephanR2&gt;merged  
(18:45) &lt;lyn_&gt;https://github.com/deegree/deegree3/pull/894  
(18:46) &lt;tfr42&gt;+1  
(18:47) &lt;dstenger&gt;+1  
(18:47) &lt;StephanR2&gt;As this pull request is very large the essetial parts of it are:  
(18:48) &lt;StephanR2&gt;- removal of the submodule deegree-tomcat see in pom.xml https://github.com/deegree/deegree3/pull/894/files#diff-2e85a88f8ac5af2edc170b2f842ccf55L29  
(18:49) &lt;StephanR2&gt;- add a new submodule wich creates a bundled tomcat see pom.xml at: https://github.com/deegree/deegree3/pull/894/files#diff-e9612556279669d885837434e6d2de15R61  
(18:49) &lt;StephanR2&gt;- also the change removes the complete subtree of deegree-misc/deegree-tomcat  
(18:50) &lt;lyn_&gt;+1  
(18:50) &lt;StephanR2&gt;+1  
(18:51) &lt;StephanR2&gt;merged  
(18:54) &lt;StephanR2&gt;https://github.com/deegree/deegree3/pull/688  
(19:09) &lt;tfr42&gt;+1  
(19:09) &lt;dstenger&gt;+1  
(19:09) &lt;StephanR2&gt;+1  
(19:09) &lt;lyn_&gt;+1  
(19:09) &lt;StephanR2&gt;merged  
(19:36) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/896  
(19:52) - lyn_ quit (Quit: Page closed)  
(19:59) &lt;dstenger&gt;+1  
(19:59) &lt;StephanR2&gt;+1  
(19:59) &lt;tfr42&gt;+1  
(19:59) &lt;StephanR2&gt;merged  
(20:10) &lt;StephanR2&gt;https://github.com/deegree/deegree3/pull/895  
(20:11) &lt;tfr42&gt;+1  
(20:11) &lt;dstenger&gt;+1  
(20:12) &lt;StephanR2&gt;+1  
(20:12) &lt;StephanR2&gt;merged  
(20:12) - dstenger quit (Quit: Page closed)
