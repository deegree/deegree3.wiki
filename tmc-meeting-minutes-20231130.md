# Meeting Minutes 2023-11-30 (Code Sprint UPH Essen - Day 1)

(10:20) &lt;StephanR&gt;Hi everybody  
(10:35) - tfr joined  
(10:37) &lt;tfr&gt;Hello  
(10:38) &lt;tfr&gt;and welcome to the deegree code sprint 2023 part 2  
(10:38) &lt;tfr&gt;We will start with some pull requests for the infrastructure  
(10:38) &lt;tfr&gt;https://github.com/deegree/infrastructure/pull/83  
(10:38) - stenger joined  
(10:39) - copierrj joined  
(10:39) &lt;stenger&gt;Currently, the RI of deegree ogcapi is not working: https://cite.deegree.org/deegree-ogcapi-1.3/datasets/kitaeinrichtung  
(10:41) &lt;tfr&gt;Let's vote for the PR to upgrade Nexus  
(10:41) &lt;tfr&gt;https://github.com/deegree/infrastructure/pull/83  
(10:41) &lt;copierrj&gt;+1  
(10:41) &lt;stenger&gt;+1  
(10:41) &lt;tfr&gt;+1  
(10:41) &lt;StephanR&gt;+1  
(10:42) &lt;StephanR&gt;merged  
(10:44) &lt;StephanR&gt;The container is pulling and restarting ...  
(10:47) &lt;StephanR&gt;Nexus is up again  
(10:48) - julianzz98 joined  
(10:48) &lt;julianzz98&gt;hi  
(10:52) &lt;stenger&gt;Restart of Docker Container of RI was executed.  
(10:52) &lt;stenger&gt;I tested the deegree ogcapi reference implementation with CITE tools and it looks fine again.  
(10:55) &lt;tfr&gt;Ok  
(10:55) &lt;tfr&gt;next PR for updating Jenkins  
(10:55) &lt;tfr&gt;https://github.com/deegree/infrastructure/pull/85  
(10:57) &lt;StephanR&gt;+1  
(10:58) &lt;tfr&gt;+1  
(10:58) &lt;stenger&gt;+1  
(10:58) &lt;copierrj&gt;+1  
(10:58) &lt;StephanR&gt;merged  
(10:59) &lt;StephanR&gt;container is pulling and restarting  
(11:00) &lt;StephanR&gt;jenkins is up again  
(11:02) - stenger quit (Quit: Client closed)  
(11:02) &lt;tfr&gt;jenkins plugins update is running  
(11:06) - stenger joined  
(11:07) &lt;tfr&gt;restarting jenkins  
(11:27) - julianzz98 quit (Quit: Client closed)  
(11:28) - tfr42 quit (Ping timeout: 252 seconds)  
(11:28) - tfr42 joined  
(11:41) - stenger quit (Quit: Client closed)  
(11:41) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1598  
(11:41) &lt;log-bot&gt;deegree3#1598 Fix documentation for SqlFeatureStoreConfigCreator options [documentation]  
(11:41) &lt;log-bot&gt;deegree3#1598  julianzz98 wants to merge 1 commits (1 files) from lat-lon:updateDocCLI-1595  
(11:41) - stenger joined  
(11:41) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1598  
(11:42) - julianzz98 joined  
(11:42) &lt;stenger&gt;+1  
(11:42) &lt;StephanR&gt;+1  
(11:42) &lt;copierrj&gt;+1  
(11:42) &lt;julianzz98&gt;+1  
(11:42) &lt;tfr&gt;+1  
(11:43) &lt;StephanR&gt;merged  
(11:44) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1597  
(11:44) &lt;log-bot&gt;deegree3#1597 Optimize deegree SPI and its documentation [enhancement,core]  
(11:44) &lt;log-bot&gt;deegree3#1597  stephanr wants to merge 3 commits (6 files) from gritGmbH:enhancement/optimize-wms-controller-spi  
(11:44) &lt;log-bot&gt;deegree3#1597  build success at 2023-11-30 10:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1597/1/display/redirect  
(11:51) &lt;copierrj&gt;+1  
(11:51) &lt;StephanR&gt;+1  
(11:51) &lt;tfr&gt;+1  
(11:52) &lt;stenger&gt;+1  
(11:54) &lt;copierrj&gt;merged  
(11:54) - copierrj quit (Quit: Client closed)  
(11:54) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1594  
(11:54) &lt;log-bot&gt;deegree3#1594 Bump org.apache.derby:derby from 10.14.2.0 to 10.17.1.0 [dependencies]  
(11:54) &lt;log-bot&gt;deegree3#1594  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.apache.derby-derby-10.17.1.0  
(11:54) &lt;log-bot&gt;deegree3#1594  build success at 2023-11-21 01:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1594/1/display/redirect  
(11:54) &lt;stenger&gt;+1  
(11:54) &lt;StephanR&gt;+1  
(11:55) &lt;tfr&gt;+1  
(11:55) - copierrj joined  
(11:55) - copierrj quit (Client Quit)  
(11:55) - copierrj joined  
(11:56) &lt;copierrj&gt;+1  
(11:56) &lt;StephanR&gt;merged  
(11:56) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1593  
(11:56) &lt;log-bot&gt;deegree3#1593 Update README.md to fix broken link [website,documentation]  
(11:56) &lt;log-bot&gt;deegree3#1593  tfr42 wants to merge 1 commits (1 files) from tfr42:tfr42-readme-patch  
(11:56) &lt;log-bot&gt;deegree3#1593  build success at 2023-11-15 18:34 see https://buildserver.deegree.org/job/pull-request/job/PR-1593/1/display/redirect  
(11:56) &lt;copierrj&gt;+1  
(11:56) &lt;stenger&gt;+1  
(11:56) &lt;StephanR&gt;+1  
(11:57) &lt;tfr&gt;+1  
(11:57) &lt;StephanR&gt;merged  
(11:58) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1550  
(11:58) &lt;log-bot&gt;deegree3#1550 Use targed gml namespace if boundedBy/geometry is in gml namespace [bug,WFS]  
(11:58) &lt;log-bot&gt;deegree3#1550  dstenger wants to merge 1 commits (2 files) from lat-lon:fixUnboundGmlNamespace-1548  
(11:58) &lt;log-bot&gt;deegree3#1550  build success at 2023-11-15 18:59 see https://buildserver.deegree.org/job/pull-request/job/PR-1550/15/display/redirect  
(12:02) &lt;copierrj&gt;+1  
(12:02) &lt;stenger&gt;+1  
(12:03) &lt;tfr&gt;+1  
(12:03) &lt;StephanR&gt;+1 (can be merged if a notice added to the documentation)  
(12:03) - stenger quit (Quit: Client closed)  
(12:03) - stenger joined  
(12:04) &lt;tfr&gt;merge request put on hold until documentation is added  
(12:11) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1118  
(12:11) &lt;log-bot&gt;deegree3#1118 NOT-MERGEABLE Fixed count limit for response paging in two situations [bug,needs rebase,contributions welcome,CI failing,contributor review]  
(12:11) &lt;log-bot&gt;deegree3#1118  stempler wants to merge 2 commits (1 files) from stempler:fix/response-paging  
(12:12) &lt;StephanR&gt;put on hold until rebased  
(12:12) &lt;tfr&gt;postponed   
(12:13) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1099  
(12:13) &lt;log-bot&gt;deegree3#1099 NOT-MERGEABLE Add missing synchronized [bug,tests failing,TMC discussion,stuck,CI and build]  
(12:13) &lt;log-bot&gt;deegree3#1099  copierrj wants to merge 2 commits (2 files) from copierrj:fix_1096  
(12:13) &lt;log-bot&gt;deegree3#1099  build error at 2023-05-13 11:52 see https://buildserver.deegree.org/job/pull-request/job/PR-1099/165/display/redirect  
(12:16) &lt;stenger&gt;postponed  
(12:17) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/832  
(12:17) &lt;log-bot&gt;deegree3#832 NOT-MERGEABLE Fix startIndex for SQL featureStore (queryByOperatorFilter) [enhancement,needs discussion,needs rebase,contributions welcome,stuck,under review,CI failing]  
(12:17) &lt;log-bot&gt;deegree3#832  RomainWieser wants to merge 1 commits (3 files) from RomainWieser:master  
(12:20) - Lyn joined  
(12:20) - Lyn is now known as Guest6959  
(12:26) &lt;StephanR&gt;Proposal to close with duplicate remark  
(12:26) &lt;StephanR&gt;+1  
(12:27) &lt;stenger&gt;+1  
(12:27) &lt;copierrj&gt;+1  
(12:27) &lt;tfr&gt;+1  
(12:27) &lt;StephanR&gt;closed with comment  
(12:28) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/823  
(12:28) &lt;log-bot&gt;deegree3#823 NOT-MERGEABLE CSW client: capability to send along custom http headers [enhancement,needs rebase,CI failing]  
(12:28) &lt;log-bot&gt;deegree3#823  awst-baum wants to merge 2 commits (3 files) from awst-austria:csw_client_http_headers  
(12:30) &lt;tfr&gt;Just a reminder the labels used depending on the state of an issue is described here:  
(12:30) &lt;tfr&gt;https://github.com/deegree/deegree3/wiki/Working-with-pull-requests  
(12:31) &lt;stenger&gt;Pull request is marked as stuck  
(12:33) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/816  
(12:33) &lt;log-bot&gt;deegree3#816 Fix axis order for urn:ogc:def:crs:EPSG::4269 in crs-definition (#1962) [bug,needs rebase,contributions welcome]  
(12:33) &lt;log-bot&gt;deegree3#816  vog wants to merge 1 commits (1 files) from m-click:bugfix/epsg4269-axis-order  
(12:33) &lt;log-bot&gt;deegree3#816  build success at 2023-11-15 19:10 see https://buildserver.deegree.org/job/pull-request/job/PR-816/94/display/redirect  
(12:44) &lt;stenger&gt;Pull request was marked as stuck.  
(12:44) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/810  
(12:44) &lt;log-bot&gt;deegree3#810 NOT-MERGEABLE Fix bug in WPS client: LiteralInputType is missing DefaultValue property [bug,needs rebase,stuck,CI failing]  
(12:44) &lt;log-bot&gt;deegree3#810  awst-baum wants to merge 1 commits (3 files) from awst-austria:wps-client-defaultvalue  
(12:44) &lt;stenger&gt;Pull request was marked as stuck.  
(12:45) &lt;julianzz98&gt;closed issue https://github.com/deegree/deegree3/issues/891  
(12:45) &lt;log-bot&gt;deegree3#891 CLOSED Add documentation for deegree tools [enhancement,documentation]  
(12:45) &lt;log-bot&gt;deegree3#891  lgoltz opened this issue on 2018-03-13 16:39 * updated 2023-11-30 11:45 * 1 comments  
(12:45) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/809  
(12:45) &lt;log-bot&gt;deegree3#809 NOT-MERGEABLE Allow replacing inline features [bug,needs discussion,needs rebase,contributions welcome,stuck,WFS]  
(12:45) &lt;log-bot&gt;deegree3#809  jarped wants to merge 3 commits (4 files) from jarped:master_replace_inline  
(12:45) &lt;log-bot&gt;deegree3#809  build pending at 2023-06-07 16:51 see https://buildserver.deegree.org/job/pull-request/job/PR-809/display/redirect  
(12:47) - julianzz98 quit (Quit: Client closed)  
(12:47) &lt;stenger&gt;Pull request was marked for deletion.  
(12:47) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/760  
(12:47) &lt;log-bot&gt;deegree3#760 NOT-MERGEABLE Method to create WPS client ExecutionResponse from status location URL [enhancement,needs rebase,under review,WPS]  
(12:47) &lt;log-bot&gt;deegree3#760  awst-baum wants to merge 1 commits (3 files) from awst-austria:wps-execresponse-from-url  
(12:47) &lt;log-bot&gt;deegree3#760  build error at 2023-05-13 11:52 see https://buildserver.deegree.org/job/pull-request/job/PR-760/148/display/redirect  
(12:48) - julianzz98 joined  
(12:48) &lt;stenger&gt;Pull request was marked as stuck.  
(12:48) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/685  
(12:48) &lt;log-bot&gt;deegree3#685 NOT-MERGEABLE Add support for partial SQL and partial post filtering in WhereBuilder [enhancement,needs rebase,contributions welcome,stuck,CI failing,WFS]  
(12:48) &lt;log-bot&gt;deegree3#685  MrSnyder wants to merge 1 commits (5 files) from m-click:improvement/wherebuilder/partial-in-memory-filtering  
(12:48) &lt;log-bot&gt;deegree3#685  build error at 2023-05-13 11:52 see https://buildserver.deegree.org/job/pull-request/job/PR-685/149/display/redirect  
(12:49) &lt;julianzz98&gt;closed issue https://github.com/deegree/deegree3/issues/1023  
(12:49) &lt;log-bot&gt;deegree3#1023 CLOSED Add deegree CLI to handbook and provide download link [website,documentation]  
(12:49) &lt;log-bot&gt;deegree3#1023  tfr42 opened this issue on 2019-12-04 11:23 * updated 2023-11-30 11:47 * 2 comments  
(12:50) &lt;stenger&gt;Pull request was marked for deletion.  
(12:50) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/333  
(12:50) &lt;log-bot&gt;deegree3#333 NOT-MERGEABLE OGC GeoPackage implementation - 3.4 [duplicate,invalid,stuck,marked for deletion]  
(12:50) &lt;log-bot&gt;deegree3#333  diegomigliavacca wants to merge 2 commits (26 files) from diegomigliavacca:deegree-gpkg-3.4  
(12:51) &lt;StephanR&gt;marked as duplicate of #1437 and closed  
(12:58) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1550  
(12:58) &lt;log-bot&gt;deegree3#1550 NOT-MERGEABLE Use targed gml namespace if boundedBy/geometry is in gml namespace [bug,WFS]  
(12:58) &lt;log-bot&gt;deegree3#1550  dstenger wants to merge 2 commits (3 files) from lat-lon:fixUnboundGmlNamespace-1548  
(12:59) &lt;StephanR&gt;A note to the documentation was added so the PR has been merged  
(13:05) - julianzz98 quit (Ping timeout: 250 seconds)  
(13:06) - Guest6959 quit (Ping timeout: 250 seconds)  
(13:06) - tfr42 quit (Ping timeout: 255 seconds)  
(13:07) - tfr quit (Ping timeout: 264 seconds)  
(13:09) - copierrj quit (Quit: Client closed)  
(13:28) - tfr joined  
(13:32) - tfr quit (Ping timeout: 260 seconds)  
(13:50) - jmckenna joined  
(13:54) - tfr42 joined  
(13:54) - tfr joined  
(13:58) - julianzz98 joined  
(14:57) - copierrj joined  
(15:24) - Tenchi quit (Quit: My Mac has gone to sleep. ZZZzzz…)  
(15:25) - Tenchi joined  
(15:27) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1569  
(15:27) &lt;log-bot&gt;deegree3#1569 Add support for JAXB3 or higher [modules]  
(15:27) &lt;log-bot&gt;deegree3#1569  tfr42 opened this issue on 2023-08-29 10:45 * updated 2023-10-04 05:49 * 3 comments  
(15:48) - tfr42 quit (Remote host closed the connection)  
(15:49) - tfr42 joined  
(16:06) &lt;tfr&gt;next merge session  
(16:06) &lt;tfr&gt;we will start with the following PR  
(16:06) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1604  
(16:06) &lt;log-bot&gt;deegree3#1604 Update commons-codec to version 1.16.0 and remove redundant groupIds [dependencies]  
(16:06) &lt;log-bot&gt;deegree3#1604  dstenger wants to merge 2 commits (4 files) from lat-lon:upgradeDependenciesAndCleanUp  
(16:06) &lt;log-bot&gt;deegree3#1604  build success at 2023-11-30 14:31 see https://buildserver.deegree.org/job/pull-request/job/PR-1604/1/display/redirect  
(16:07) &lt;copierrj&gt;+1  
(16:07) &lt;StephanR&gt;+1  
(16:07) &lt;tfr&gt;+1  
(16:07) &lt;stenger&gt;+1  
(16:09) &lt;StephanR&gt;merged  
(16:10) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1603  
(16:10) &lt;log-bot&gt;deegree3#1603 Upgraded to Primefaces 13.0.3 [dependencies]  
(16:10) &lt;log-bot&gt;deegree3#1603  tfr42 wants to merge 1 commits (1 files) from tfr42:fix/primefaces  
(16:10) &lt;log-bot&gt;deegree3#1603  build success at 2023-11-30 14:07 see https://buildserver.deegree.org/job/pull-request/job/PR-1603/1/display/redirect  
(16:10) &lt;copierrj&gt;+1  
(16:10) &lt;tfr&gt;+1  
(16:10) &lt;StephanR&gt;+1  
(16:10) &lt;stenger&gt;+1  
(16:10) &lt;StephanR&gt;merged  
(16:11) - Lyn joined  
(16:11) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1602  
(16:11) &lt;log-bot&gt;deegree3#1602 Upgrade of Maven plugins [dependencies]  
(16:11) &lt;log-bot&gt;deegree3#1602  tfr42 wants to merge 1 commits (1 files) from tfr42:fix/pluginsDependencies  
(16:11) &lt;log-bot&gt;deegree3#1602  build success at 2023-11-30 14:07 see https://buildserver.deegree.org/job/pull-request/job/PR-1602/1/display/redirect  
(16:11) - Lyn is now known as Guest231  
(16:11) &lt;copierrj&gt;+1  
(16:11) &lt;stenger&gt;+1  
(16:11) &lt;Guest231&gt;+1  
(16:12) &lt;StephanR&gt;+1  
(16:12) &lt;tfr&gt;+1  
(16:12) &lt;StephanR&gt;merged  
(16:12) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1601  
(16:12) &lt;log-bot&gt;deegree3#1601 Added srid in created SQL for blob mode and PostgreSQL [core]  
(16:12) &lt;log-bot&gt;deegree3#1601  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/sridInCreatedSqlPostgresqlBlob-1578  
(16:12) &lt;log-bot&gt;deegree3#1601  build success at 2023-11-30 14:20 see https://buildserver.deegree.org/job/pull-request/job/PR-1601/1/display/redirect  
(16:15) &lt;copierrj&gt;+1  
(16:15) &lt;stenger&gt;+1  
(16:16) &lt;tfr&gt;+1 (I will add a short sentence to the wiki page upgrade guide)  
(16:16) &lt;StephanR&gt;+1  
(16:17) - Guest231 quit (Quit: Client closed)  
(16:17) - LynG joined  
(16:17) &lt;StephanR&gt;merged  
(16:18) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1600  
(16:18) &lt;log-bot&gt;deegree3#1600 NOT-MERGEABLE Updating security policy  [TMC discussion,website,documentation]  
(16:18) &lt;log-bot&gt;deegree3#1600  tfr42 wants to merge 1 commits (1 files) from tfr42:fix/securityPolicy  
(16:18) &lt;log-bot&gt;deegree3#1600  build success at 2023-11-30 14:20 see https://buildserver.deegree.org/job/pull-request/job/PR-1600/1/display/redirect  
(16:18) &lt;copierrj&gt;+1  
(16:18) &lt;StephanR&gt;+1  
(16:18) &lt;LynG&gt;+1  
(16:18) &lt;tfr&gt;+1  
(16:18) &lt;stenger&gt;+1  
(16:19) &lt;StephanR&gt;merged  
(16:19) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1599  
(16:19) &lt;log-bot&gt;deegree3#1599 Upgrade of Spring Boot, Batch and core Framework to latest bugfix version [dependencies]  
(16:19) &lt;log-bot&gt;deegree3#1599  tfr42 wants to merge 2 commits (1 files) from tfr42:fix/upgradeSpringDependencies  
(16:19) &lt;log-bot&gt;deegree3#1599  build success at 2023-11-30 12:42 see https://buildserver.deegree.org/job/pull-request/job/PR-1599/2/display/redirect  
(16:20) &lt;stenger&gt;+1  
(16:20) &lt;copierrj&gt;+1  
(16:20) &lt;StephanR&gt;+1  
(16:21) &lt;LynG&gt;+1  
(16:21) &lt;tfr&gt;+1  
(16:21) &lt;StephanR&gt;merged  
(16:30) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1549  
(16:30) &lt;log-bot&gt;deegree3#1549 Re-activate GitHub actions [enhancement,TMC discussion,CI and build]  
(16:30) &lt;log-bot&gt;deegree3#1549  tfr42 wants to merge 4 commits (1 files) from deegree:tfr42-patch-1  
(16:30) &lt;log-bot&gt;deegree3#1549  build success at 2023-11-30 15:02 see https://buildserver.deegree.org/job/pull-request/job/PR-1549/17/display/redirect  
(16:32) &lt;copierrj&gt;+1  
(16:32) &lt;tfr&gt;+1  
(16:32) &lt;StephanR&gt;+1 (we have to observer and maybe disable it if it caused issues later)  
(16:32) &lt;StephanR&gt;merged  
(16:39) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/356  
(16:39) &lt;log-bot&gt;deegree3#356 [3.4-pre15] JSF-Console xmleditor allows to read/(partial write) any files on system [bug,ready,console,CVE]  
(16:39) &lt;log-bot&gt;deegree3#356  stephanr opened this issue on 2014-08-07 13:42 * updated 2019-11-19 17:31 * 0 comments  
(16:42) &lt;tfr&gt;OK, any other PR to merge for bugfix version 3.5.4  
(16:43) &lt;tfr&gt;I do propose to start the release pipeline for v3.5.4  
(16:43) &lt;copierrj&gt;+1  
(16:43) &lt;StephanR&gt;+1  
(16:43) &lt;LynG&gt;+1  
(16:43) &lt;julianzz98&gt;+1  
(16:45) &lt;tfr&gt;Build has been started  
(16:45) &lt;tfr&gt;https://buildserver.deegree.org/job/deegree-3.5-release-pipeline/22/  
(16:58) &lt;StephanR&gt;https://search.maven.org/artifact/org.glassfish.jaxb/jaxb-runtime/4.0.4/jar  
(17:01) &lt;StephanR&gt;https://eclipse-ee4j.github.io/jaxb-ri/4.0.3/docs/ch03.html#deployment-maven-coordinates  
(17:10) - tfr42 quit (Ping timeout: 246 seconds)  
(17:11) - tfr quit (Ping timeout: 268 seconds)  
(17:15) - tfr42 joined  
(17:16) - tfr joined  
(17:24) - tfr quit (Ping timeout: 255 seconds)  
(17:25) - tfr42 quit (Ping timeout: 264 seconds)  
(17:45) - tfr42 joined  
(17:45) - tfr joined  
(17:49) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/1592  
(17:49) &lt;log-bot&gt;deegree3#1592 Styles template for type 'SE' and XML config template 'text' is invalid  [bug,console]  
(17:49) &lt;log-bot&gt;deegree3#1592  julianzz98 opened this issue on 2023-11-09 14:05 * updated 2023-11-09 14:06 * 0 comments  
(17:58) &lt;tfr&gt;bugfix release 3.5.4 prepared  
(17:59) &lt;tfr&gt;docker image available  
(18:02) &lt;tfr&gt;https://hub.docker.com/r/deegree/deegree3-docker/tags  
(18:37) &lt;copierrj&gt;fyi: https://github.com/deegree/deegree3/pull/1608  
(18:37) &lt;log-bot&gt;deegree3#1608 Reenable disabled unit test and fix bugs  
(18:37) &lt;log-bot&gt;deegree3#1608  copierrj wants to merge 3 commits (2 files) from deegree:fix_1096_2  
(19:22) - julianzz98 quit (Quit: Client closed)  
(19:35) - copierrj quit (Quit: Client closed)  
(19:43) - LynG quit (Ping timeout: 250 seconds)  
(19:45) - tfr42 quit (Ping timeout: 256 seconds)  
(19:46) - tfr quit (Ping timeout: 256 seconds)  
(19:47) - stenger quit (Ping timeout: 250 seconds)  
(19:59) - tfr42 joined  
(20:01) - tfr joined  
(20:03) - tfr42 quit (Remote host closed the connection)  
(20:03) - tfr42 joined  