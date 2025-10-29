# TMC Meeting Minutes 2025-10-15 / CodeSprint 2025 Day 1 (UPH Essen)  

(08:48) &lt;tfr42&gt; Hi  
(09:10) &lt;StephanR&gt; Welcome to the CodeSprint 2025 in Unperfekthaus Essen  
(09:11) &lt;copierrj&gt; hi  
(09:15) &lt;dstenger&gt; Hi all  
(09:15) &lt;dstenger&gt; Welcome to the code sprint  
(09:16) &lt;dstenger&gt; My proposal is to collect topics in this project: https://github.com/orgs/deegree/projects/9/views/1  
(09:38) &lt;tfr42&gt; all information about the code sprint are in wiki page: https://github.com/deegree/deegree3/wiki/CodeSprint_20251015_UPH  
(10:03) &lt;tfr42&gt; Let's collect possible work items for day 1  
(10:03) &lt;tfr42&gt; https://github.com/deegree/deegree3/issues/686  
(10:03) &lt;log-bot&gt; deegree3#686 Use official Oracle Maven repository for Oracle JDBC driver and other Oracle dependencies  [enhancement,needs discussion,documentation]  
(10:03) &lt;log-bot&gt; deegree3#686  tfr42 opened this issue on 2016-03-07 09:39 * updated 2018-04-07 10:59 * 1 comments  
(10:04) &lt;StephanR&gt; I will check if #686 can be closed or updated  
(10:14) &lt;tfr42&gt; https://github.com/deegree/deegree3/issues/1876  
(10:14) &lt;log-bot&gt; deegree3#1876 Limit references to external repositories used during build [TMC discussion,CI and build]  
(10:14) &lt;log-bot&gt; deegree3#1876  tfr42 opened this issue on 2025-10-15 10:14 * updated 2025-10-15 10:14 * 0 comments  
(10:30) &lt;StephanR&gt; I checked the situation on Oracle Raster drivers for deegree3#686 and closed it as the current setup used ist still the best solution to this issue by using most dependencies from Maven Central  
(10:46) &lt;dstenger&gt; Let's discuss https://github.com/deegree/deegree-ogcapi/pull/174  
(10:46) &lt;log-bot&gt; deegree-ogcapi#174 Migrate to JakartaEE 10 API [dependencies,build,java]  
(10:46) &lt;log-bot&gt; deegree-ogcapi#174  tfr42 wants to merge 9 commits (116 files) from lat-lon:feature/migrateToJakartaEE-146  
(10:46) &lt;log-bot&gt; deegree-ogcapi#174  build success at 2025-10-10 10:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-174/6/display/redirect  
(10:47) &lt;tfr42&gt; First PR to decide on:https://github.com/deegree/deegree-ogcapi/issues/146  
(10:47) &lt;log-bot&gt; deegree-ogcapi#146 Upgrade to deegree 3.6 (JDK 17/Jakarta EE 10) [enhancement]  
(10:47) &lt;log-bot&gt; deegree-ogcapi#146  tfr42 opened this issue on 2025-03-18 16:09 * updated 2025-10-13 11:04 * 3 comments  
(10:50) &lt;tfr42&gt; +1  
(10:50) &lt;copierrj&gt; +1  
(10:50) &lt;lyngo&gt; +1  
(10:51) &lt;dstenger&gt; +1  
(10:51) &lt;julianzz98&gt; +1  
(10:52) &lt;StephanR&gt; +1  
(10:55) &lt;copierrj&gt; merged  
(11:11) &lt;julianzz98&gt; What about https://github.com/deegree/deegree-ogcapi/issues/117?  
(11:11) &lt;log-bot&gt; deegree-ogcapi#117 Help documentation not reachable via webapp [bug]  
(11:11) &lt;log-bot&gt; deegree-ogcapi#117  dstenger opened this issue on 2024-04-24 09:33 * updated 2025-04-04 18:08 * 1 comments  
(11:11) &lt;julianzz98&gt; would be a nice fix for 2.0  
(11:17) &lt;tfr42&gt; Regarding our decission to keep the namespace URL and root element name the issue https://github.com/deegree/deegree-ogcapi/issues/149#issuecomment-3405910574 was updated.  
(11:17) &lt;log-bot&gt; deegree-ogcapi#149 Rename deegree OGC API - Features in documentation to deegree ogcapi [documentation]  
(11:17) &lt;log-bot&gt; deegree-ogcapi#149  tfr42 opened this issue on 2025-03-21 19:59 * updated 2025-10-15 11:16 * 1 comments  
(14:00) &lt;StephanR&gt; https://github.com/apache/maven-assembly-plugin/blob/07906edc55f5cde12e80c14655edbf6ba486f564/src/main/java/org/apache/maven/plugins/assembly/archive/phase/ModuleSetAssemblyPhase.java#L129C67-L129C85  
(15:41) &lt;tfr42&gt; A new PR for our build infrastructure...  
(15:41) &lt;tfr42&gt; PR https://github.com/deegree/infrastructure/pull/111  
(15:43) &lt;copierrj&gt; +1  
(15:47) &lt;StephanR&gt; +1  
(15:49) &lt;lyngo&gt; +1  
(15:49) &lt;copierrj&gt; merged  
(15:51) &lt;StephanR&gt; The Jenkins container was recreated and has started  
(16:56) &lt;dstenger&gt; https://central.sonatype.com/artifact/jfree/jfreechart  
(16:56) &lt;dstenger&gt; https://central.sonatype.com/artifact/jfree/jfreechart  
(17:23) &lt;dstenger&gt; https://repo.osgeo.org/repository/geotools-releases/  
(17:23) &lt;dstenger&gt; https://repo.osgeo.org/repository/geotools-releases/  
(17:36) &lt;StephanR&gt; the script for deegree-3.6-publish has ben updated as well  
