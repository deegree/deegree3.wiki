# TMC Meeting Minutes 2025-11-26

(17:00) &lt;dstenger&gt;Hi  
(17:01) &lt;julianzz98&gt;hi  
(17:01) &lt;StephanR&gt;Hi  
(17:01) - tfr80 joined  
(17:02) &lt;tfr80&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/sdn-mgns-nhe  
(17:02) &lt;StephanR&gt;Hi  
(17:08) &lt;tfr80&gt;Hello and welcome to our TMC meeting  
(17:08) &lt;tfr80&gt;Any open tasks from last meeting  
(17:08) &lt;tfr80&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20251112  
(17:08) &lt;tfr80&gt;?  
(17:09) &lt;StephanR&gt;- Results of testing deegree 3.6.3 against actual Oracle Spatial/GeoRaster database  
(17:10) &lt;tfr80&gt;Status of the releases for  
(17:10) &lt;tfr80&gt;- deegree webservices 3.6.3  
(17:10) &lt;tfr80&gt;- deegree ogcapi 2.0.0  
(17:10) &lt;dstenger&gt;FOSSGIS 2026  
(17:11) &lt;tfr80&gt;User Meeting at FOSSGIS conference 2026 in Goettingen, Germany  
(17:11) - copierrj joined  
(17:11) &lt;copierrj&gt;hi  
(17:12) &lt;StephanR&gt;Hi  
(17:12) &lt;StephanR&gt;https://meet.google.com/sdn-mgns-nhe  
(17:12) &lt;dstenger&gt;Hi  
(17:12) &lt;tfr80&gt;Are there any other topics for today?  
(17:12) &lt;copierrj&gt;GeoJson reader?  
(17:15) &lt;tfr80&gt;Anything else?  
(17:15) &lt;tfr80&gt;Then let's start with the status of the last published releases  
(17:16) &lt;tfr80&gt;deegree 3.6.3 is published  
(17:16) &lt;tfr80&gt;https://github.com/deegree/deegree3/releases/tag/deegree-3.6.3  
(17:19) &lt;tfr80&gt;deegree ogcapi 2.0.0 was built but the release was set to "pre-release"  
(17:19) &lt;tfr80&gt;https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-2.0.0  
(17:19) &lt;julianzz98&gt;Bug Issue: https://github.com/deegree/deegree-ogcapi/issues/185  
(17:19) &lt;log-bot&gt;deegree-ogcapi#185 Requesting the GML application schema of a collection with HTTP schema references results in an error [bug]  
(17:19) &lt;log-bot&gt;deegree-ogcapi#185  julianzz98 opened this issue on 2025-11-19 18:47 * updated 2025-11-19 18:48 * 0 comments  
(17:20) &lt;julianzz98&gt;ignore  
(17:20) &lt;tfr80&gt;It fails during startup due to the following error  
(17:20) &lt;julianzz98&gt;https://github.com/deegree/deegree-ogcapi/pull/184  
(17:20) &lt;log-bot&gt;deegree-ogcapi#184 Removed commons-collections4 dependency [bug,dependencies]  
(17:20) &lt;log-bot&gt;deegree-ogcapi#184  julianzz98 wants to merge 1 commits (1 files) from lat-lon:fix/removeCommonsCollectionsDependency-1003  
(17:20) &lt;log-bot&gt;deegree-ogcapi#184  build success at 2025-11-19 18:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-184/1/display/redirect  
(17:22) &lt;copierrj&gt;+1  
(17:22) &lt;dstenger&gt;+1  
(17:22) &lt;StephanR&gt;+1  
(17:22) &lt;tfr80&gt;+1  
(17:23) &lt;julianzz98&gt;+1  
(17:23) &lt;copierrj&gt;emrged  
(17:23) &lt;copierrj&gt;merged  
(17:28) &lt;StephanR&gt;The latest artefact is https://repo.deegree.org/repository/public/org/deegree/deegree/3.6.3/deegree-3.6.3-bom.pom  
(17:29) &lt;tfr80&gt; This shall be used within the deegree ogcapi project to avoid clashes of dependency versions  
(17:30) &lt;tfr80&gt;Next point on the agenda  
(17:30) &lt;tfr80&gt;results of testing deegree 3.6.3 against actual Oracle Spatial/GeoRaster database  
(17:30) &lt;StephanR&gt;As planed i did some testig against Oracle AI Database 26ai Free Release 23.26.0.0.0 and Spatial and GeoRaster was working fine.  
(17:34) &lt;StephanR&gt;The check was made with the version stated in the documentation (ojdbc17.jar)  
(17:36) &lt;tfr80&gt;Ok, then let's move on  
(17:37) &lt;StephanR&gt;Also ojdbc11.jar works fine as well  
(17:37) &lt;tfr80&gt;great  
(17:38) &lt;tfr80&gt;May be a PR to upgrade the JDBC driver for the build from ojdbc11-23.4.0.24.05.jar to ojdbc17-23.26.0.0.0.jar  
(17:40) &lt;StephanR&gt;Current not required  
(17:40) &lt;tfr80&gt;Ok, good!  
(17:40) &lt;tfr80&gt;Then next topic  
(17:40) &lt;tfr80&gt;23.26.0.0.0  
(17:40) &lt;tfr80&gt;User Meeting at FOSSGIS conference 2026  
(17:42) &lt;tfr80&gt;The program will be published soon. Then we know when it will took place.  
(17:43) &lt;copierrj&gt;🤞  
(17:43) &lt;tfr80&gt;There will be a code sprint at Saturday  
(17:43) &lt;tfr80&gt;I will join the code sprint  
(17:45) &lt;tfr80&gt;Next topic  
(17:45) &lt;tfr80&gt;the feature request to have an implementation of a GeoJson reader within deegree  
(17:49) &lt;tfr80&gt;Are there any reliable Java APIs available to read/write GeoJson?  
(17:53) &lt;tfr80&gt;https://github.com/ngageoint/simple-features-geojson-java  
(17:53) &lt;tfr80&gt;https://github.com/locationtech/jts/tree/master/modules/io/common/src/main/java/org/locationtech/jts/io/geojson  
(17:55) &lt;tfr80&gt;https://github.com/geotools/geotools/tree/main/modules/unsupported/geojson-core/src/main/java/org/geotools/data/geojson  
(17:57) &lt;copierrj&gt;Currently contemplating to implement a reader in to parse GeoJson into deegree Geometry objects.  
(17:58) &lt;copierrj&gt;Preferable without adding additional dependencies.  
(17:58) &lt;tfr80&gt;That would be great!  
(18:01) &lt;tfr80&gt;Then finally let's have a look on open PR...  
(18:01) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1907  
(18:01) &lt;log-bot&gt;deegree3#1907 Add support of CQL2 Filter IN list, NOT IN list and OR [WFS,OGCAPI,core]  
(18:01) &lt;log-bot&gt;deegree3#1907  lgoltz wants to merge 2 commits (3 files) from lat-lon:feature/cql2InList-1000  
(18:01) &lt;log-bot&gt;deegree3#1907  build success at 2025-11-18 08:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1907/2/display/redirect  
(18:04) &lt;copierrj&gt;+1  
(18:04) &lt;tfr80&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) &lt;dstenger&gt;+1  
(18:05) &lt;julianzz98&gt;+1  
(18:05) &lt;copierrj&gt;merged  
(18:05) &lt;tfr80&gt;https://github.com/deegree/deegree3/pull/1909  
(18:05) &lt;log-bot&gt;deegree3#1909 Set legacy JdbcConnection format to deprecated [documentation,workspace]  
(18:05) &lt;log-bot&gt;deegree3#1909  tfr42 wants to merge 1 commits (3 files) from lat-lon:fix/documentationLegacyConnectionDeprecated-1906  
(18:05) &lt;log-bot&gt;deegree3#1909  build success at 2025-11-24 16:38 see https://buildserver.deegree.org/job/pull-request/job/PR-1909/1/display/redirect  
(18:06) &lt;StephanR&gt;+1  
(18:07) &lt;copierrj&gt;+1  
(18:07) &lt;tfr80&gt;+1  
(18:07) &lt;dstenger&gt;+1  
(18:07) &lt;julianzz98&gt;+1  
(18:08) &lt;copierrj&gt;merged  
(18:08) &lt;julianzz98&gt;https://github.com/deegree/deegree-ogcapi/pull/186  
(18:08) &lt;log-bot&gt;deegree-ogcapi#186 Change logging framework from Log4j to Logback [documentation,feature]  
(18:08) &lt;log-bot&gt;deegree-ogcapi#186  julianzz98 wants to merge 2 commits (8 files) from lat-lon:feature/switchLoggingToLogback-1008-219  
(18:08) &lt;log-bot&gt;deegree-ogcapi#186  build success at 2025-11-21 18:49 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-186/1/display/redirect  
(18:08) &lt;tfr80&gt;+1  
(18:09) &lt;copierrj&gt;+1  
(18:09) &lt;julianzz98&gt;+1  
(18:09) &lt;StephanR&gt;+1  
(18:09) &lt;dstenger&gt;+1  
(18:09) &lt;copierrj&gt;merged  
(18:09) &lt;tfr80&gt;https://github.com/deegree/deegree-ogcapi/pull/187  
(18:10) &lt;log-bot&gt;deegree-ogcapi#187 NOT-MERGEABLE Improved github action to build container image for each webapp [build]  
(18:10) &lt;log-bot&gt;deegree-ogcapi#187  tfr42 wants to merge 1 commits (2 files) from deegree:feature/matrixBuildImages  
(18:10) &lt;log-bot&gt;deegree-ogcapi#187  build success at 2025-11-21 22:49 see https://buildserver.deegree.org/job/ogcapi-pr/job/feature%252FmatrixBuildImages/1/display/redirect  
(18:10) &lt;log-bot&gt;deegree-ogcapi#187  build success at 2025-11-25 14:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-187/1/display/redirect  
(18:11) &lt;julianzz98&gt;+1  
(18:12) &lt;copierrj&gt;+1  
(18:12) &lt;StephanR&gt;+1  
(18:12) &lt;dstenger&gt;+1  
(18:14) &lt;copierrj&gt;merbed  
(18:14) &lt;copierrj&gt;merged  
(18:14) &lt;julianzz98&gt;https://github.com/deegree/deegree-ogcapi/pull/181  
(18:14) &lt;log-bot&gt;deegree-ogcapi#181 Added cyclonedx-maven-plugin to generate SBOM artifacts [enhancement,build]  
(18:14) &lt;log-bot&gt;deegree-ogcapi#181  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/sbomArtifact-1001  
(18:14) &lt;log-bot&gt;deegree-ogcapi#181  build success at 2025-11-17 10:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-181/1/display/redirect  
(18:14) &lt;tfr80&gt;+1  
(18:15) &lt;dstenger&gt;+1  
(18:15) &lt;julianzz98&gt;+1  
(18:15) &lt;StephanR&gt;+1  
(18:15) &lt;copierrj&gt;+1  
(18:15) &lt;copierrj&gt;merged  
(18:16) &lt;tfr80&gt;Let's provide a bugfix release for deegree webservices and deegree ogcapi?  
(18:16) &lt;julianzz98&gt;+1  
(18:16) &lt;tfr80&gt;+1  
(18:16) &lt;StephanR&gt;+1  
(18:16) &lt;dstenger&gt;+1  
(18:17) &lt;copierrj&gt;+1  
(18:17) &lt;tfr80&gt;Then let's conclude the meeting... with when to meet next?  
(18:18) &lt;copierrj&gt;10th of December?  
(18:18) &lt;StephanR&gt;+1  
(18:18) &lt;julianzz98&gt;+1  
(18:18) &lt;dstenger&gt;+1  
(18:18) &lt;tfr80&gt;+1  
(18:19) &lt;copierrj&gt;+1  
(18:20) &lt;copierrj&gt;bye  
