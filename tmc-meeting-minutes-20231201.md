# Meeting Minutes 2023-12-01 (Code Sprint UPH Essen - Day 2)

(09:22) - tfr42 quit (Ping timeout: 252 seconds)  
(09:23) - tfr quit (Ping timeout: 240 seconds)  
(09:28) - copierrj quit (Quit: Client closed)  
(09:30) - julianzz98 joined  
(09:41) - tfr42 joined  
(09:41) - tfr joined  
(10:23) &lt;StephanR&gt;Good morning  
(10:23) - stenger joined  
(10:23) &lt;tfr&gt;Good morning, second day of the deegree code sprint 2023   
(10:24) &lt;tfr&gt;We will start with some pull requests for deegree OGC API  
(10:24) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/107  
(10:24) &lt;log-bot&gt;deegree-ogcapi#107 Upgrade maven plugins to latest bugfix version  
(10:24) &lt;log-bot&gt;deegree-ogcapi#107  tfr42 wants to merge 1 commits (2 files) from lat-lon:upgradePlugins-107  
(10:24) &lt;log-bot&gt;deegree-ogcapi#107  build success at 2023-11-15 21:10 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-107/1/display/redirect  
(10:24) - copierrj joined  
(10:24) - LynG joined  
(10:25) &lt;copierrj&gt;+1  
(10:25) &lt;LynG&gt;+1  
(10:25) &lt;stenger&gt;+1  
(10:25) &lt;StephanR&gt;+1  
(10:26) &lt;tfr&gt;+1  
(10:26) &lt;StephanR&gt;merged  
(10:27) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/108  
(10:27) &lt;log-bot&gt;deegree-ogcapi#108 Upgrade deegree and jaxb to latest bugfix version [dependencies]  
(10:27) &lt;log-bot&gt;deegree-ogcapi#108  tfr42 wants to merge 2 commits (1 files) from lat-lon:upgradeDependencies-108  
(10:27) &lt;StephanR&gt;+1  
(10:27) &lt;tfr&gt;+1  
(10:27) &lt;LynG&gt;+1  
(10:28) &lt;copierrj&gt;+1  
(10:29) &lt;StephanR&gt;merged  
(10:30) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/109  
(10:30) &lt;log-bot&gt;deegree-ogcapi#109 Fix swagger version in pom.xml to reduce vulnerabilities [dependencies]  
(10:30) &lt;log-bot&gt;deegree-ogcapi#109  tfr42 wants to merge 1 commits (1 files) from lat-lon:snyk-fix-303fea81e4aa459f4d326168d19b41da  
(10:30) &lt;log-bot&gt;deegree-ogcapi#109  build success at 2023-11-15 21:08 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-109/1/display/redirect  
(10:30) &lt;copierrj&gt;+1  
(10:30) &lt;StephanR&gt;+1  
(10:30) &lt;tfr&gt;+1  
(10:30) &lt;LynG&gt;+1  
(10:31) &lt;StephanR&gt;merged  
(10:32) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/110  
(10:32) &lt;log-bot&gt;deegree-ogcapi#110 NOT-MERGEABLE Fix jersey version in pom.xml to reduce vulnerabilities [dependencies,inProgress]  
(10:32) &lt;log-bot&gt;deegree-ogcapi#110  tfr42 wants to merge 1 commits (1 files) from lat-lon:snyk-fix-29f70b985bb1444d910d9eabd7a5caed  
(10:32) &lt;log-bot&gt;deegree-ogcapi#110  build error at 2023-11-15 21:08 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-110/1/display/redirect  
(10:32) &lt;tfr&gt;build failed  
(10:32) &lt;tfr&gt;we have to postpone it  
(10:32) &lt;tfr&gt;needs rework  
(10:36) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/98  
(10:36) &lt;log-bot&gt;deegree-ogcapi#98 Relocate schema files for deegree OGCAPI to schemas/ogcapi [enhancement]  
(10:36) &lt;log-bot&gt;deegree-ogcapi#98  julianzz98 wants to merge 3 commits (11 files) from lat-lon:relocateSchemaFiles-19  
(10:36) &lt;log-bot&gt;deegree-ogcapi#98  build success at 2023-09-06 18:35 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-98/8/display/redirect  
(10:37) &lt;copierrj&gt;+1  
(10:37) &lt;StephanR&gt;+1  
(10:39) &lt;tfr&gt;+1  
(10:39) &lt;stenger&gt;+1  
(10:40) &lt;StephanR&gt;merged  
(11:03) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/1543  
(11:03) &lt;log-bot&gt;deegree3#1543 Update deegree documentation for upcoming 3.5 bugfix release [enhancement,contributions welcome,documentation]  
(11:03) &lt;log-bot&gt;deegree3#1543  julianzz98 opened this issue on 2023-07-12 15:59 * updated 2023-08-23 22:12 * 0 comments  
(11:04) &lt;julianzz98&gt;Can I change the issue to milestone 3.6?  
(11:06) &lt;tfr&gt;added issue to task list in https://github.com/deegree/deegree3/issues/1464  
(11:06) &lt;log-bot&gt;deegree3#1464 Preparing next release version (deegree web services 3.6) [needs discussion,TMC discussion]  
(11:06) &lt;log-bot&gt;deegree3#1464  tfr42 opened this issue on 2023-02-01 17:35 * updated 2023-12-01 10:05 * 2 comments  
(11:12) &lt;StephanR&gt;Can somebody have a look at these line of code:  
(11:12) &lt;StephanR&gt;[ERROR] org.deegree.commons.xml.XMLAdapterTest.testGetNodeAsString -- Time elapsed: 0 s &lt;&lt;&lt; ERROR!  
(11:12) &lt;StephanR&gt;java.lang.NoClassDefFoundError: javax/activation/DataSource  
(11:12) &lt;StephanR&gt;   at org.deegree.commons.xml.XMLAdapterTest.setUp(XMLAdapterTest.java:83)  
(11:12) &lt;StephanR&gt;I do not see why javax.activation is an issue here?  
(11:21) &lt;tfr&gt;Is it in the test dependencies?  
(11:21) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/97  
(11:21) &lt;log-bot&gt;deegree-ogcapi#97 Added deegree-ogcapi-schema, Deploy deegree-ogcapi-schema and deegree-ogcapi-documentation [enhancement]  
(11:21) &lt;log-bot&gt;deegree-ogcapi#97  lgoltz wants to merge 2 commits (5 files) from lat-lon:publishSchemaAndDocumentation-19-20  
(11:21) &lt;StephanR&gt;it is comming from the test, so it is possible  
(11:24) &lt;tfr&gt;your votes for the PR #97 please  
(11:24) &lt;tfr&gt;+1  
(11:25) &lt;stenger&gt;+1  
(11:25) &lt;StephanR&gt;+1  
(11:25) &lt;julianzz98&gt;+1  
(11:27) &lt;copierrj&gt;+1  
(11:27) &lt;StephanR&gt;merged  
(11:48) - copierrj quit (Quit: Client closed)  
(11:56) &lt;julianzz98&gt;2023-12-01 10:54:17,513 WARN o.d.l.p.f.FeatureLayerData [http-nio-8080-exec-2] Data could not be fetched from the feature store. The error was 'java.lang.RuntimeException: Unsupported database file version or invalid file header in file "/root/.deegree/deegree-workspace-utah/data/utah/vector/SGID100_RoadsDLG100.mv.db" [90048-220]'.  
(11:56) - copierrj joined  
(11:57) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/1592  
(11:57) &lt;log-bot&gt;deegree3#1592 Styles template for type 'SE' and XML config template 'text' is invalid  [bug,console]  
(11:57) &lt;log-bot&gt;deegree3#1592  julianzz98 opened this issue on 2023-11-09 14:05 * updated 2023-11-09 14:06 * 0 comments  
(11:57) - julianzz98 quit (Quit: Client closed)  
(11:57) - julianzz98 joined  
(12:01) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1611  
(12:01) &lt;log-bot&gt;deegree3#1611 Update catalog resolver for Jakarta EE [dependencies,core]  
(12:01) &lt;log-bot&gt;deegree3#1611  stephanr wants to merge 1 commits (2 files) from gritGmbH:enhancement/update-catalog-resolver-for-jakarta  
(12:04) &lt;tfr&gt;+1  
(12:04) &lt;LynG&gt;+1  
(12:04) &lt;StephanR&gt;+1  
(12:04) &lt;copierrj&gt;+1  
(12:04) &lt;stenger&gt;+1  
(12:05) &lt;tfr&gt;merged  
(12:07) &lt;tfr&gt;release build for jaxb-resolver is started  
(12:07) &lt;tfr&gt;https://buildserver.deegree.org/view/misc/job/internal/job/jaxb-resolver/15/  
(12:07) &lt;tfr&gt;next version 1.2  
(12:09) &lt;tfr&gt;version 1.2 is pushed to repo and availab  
(12:09) &lt;tfr&gt;version 1.2 is pushed to repo and available  
(12:09) &lt;tfr&gt;next PR is again for deegree OGC API  
(12:09) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/102  
(12:10) &lt;log-bot&gt;deegree-ogcapi#102 Enable GitHub actions for docker [enhancement,build]  
(12:10) &lt;log-bot&gt;deegree-ogcapi#102  tfr42 wants to merge 4 commits (4 files) from deegree:enableGitHubActionsForDocker  
(12:10) &lt;log-bot&gt;deegree-ogcapi#102  build success at 2023-12-01 10:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-102/10/display/redirect  
(12:11) &lt;copierrj&gt;+1  
(12:11) &lt;stenger&gt;+1  
(12:11) &lt;StephanR&gt;+1  
(12:11) &lt;LynG&gt;+1  
(12:11) &lt;tfr&gt;+1  
(12:12) &lt;StephanR&gt;merged  
(12:12) &lt;tfr&gt;Cool, then I will prepare deegree OGCAPI rel.ver. 1.3.0  
(12:14) &lt;tfr&gt;I would like to remove the outdated, disabled jenkins job  
(12:14) &lt;tfr&gt;https://buildserver.deegree.org/job/deegree-3.5-release/  
(12:14) &lt;tfr&gt;Is this OK?  
(12:15) &lt;julianzz98&gt;ok  
(12:15) &lt;tfr&gt;It was replaced by https://buildserver.deegree.org/job/deegree-3.5-release-pipeline/  
(12:15) &lt;StephanR&gt;ok  
(12:15) &lt;StephanR&gt;+1  
(12:15) &lt;copierrj&gt;+1  
(12:21) &lt;stenger&gt;+1  
(12:30) &lt;tfr&gt;removed  
(12:31) &lt;tfr&gt;Another build job which can be removed   
(12:31) &lt;tfr&gt;https://buildserver.deegree.org/view/deegree-ogcapi/job/deegree-ogcapi-deegree-openjdk11/  
(12:33) &lt;StephanR&gt;+1  
(12:33) &lt;julianzz98&gt;+1  
(12:33) &lt;copierrj&gt;+1  
(12:33) &lt;stenger&gt;+1  
(12:33) &lt;tfr&gt;removed  
(12:52) - stenger quit (Quit: Client closed)  
(12:53) - tfr42 quit (Ping timeout: 256 seconds)  
(12:53) - tfr quit (Ping timeout: 264 seconds)  
(12:54) - tfr joined  
(12:59) - tfr quit (Ping timeout: 255 seconds)  
(13:01) - julianzz98 quit (Ping timeout: 250 seconds)  
(13:04) - tfr42 joined  
(13:05) - tfr joined  
(13:08) - LynG quit (Ping timeout: 250 seconds)  
(13:08) - tfr42 quit (Ping timeout: 255 seconds)  
(13:09) - tfr42 joined  
(13:12) - copierrj quit (Quit: Client closed)  
(13:13) - tfr42 quit (Ping timeout: 255 seconds)  
(13:13) - tfr quit (Ping timeout: 255 seconds)  
(13:26) - tfr joined  
(13:27) - tfr42 joined  
(13:31) - tfr42 quit (Ping timeout: 246 seconds)  
(13:33) - tfr quit (Ping timeout: 256 seconds)  
(13:45) - tfr joined  
(13:50) - tfr quit (Ping timeout: 255 seconds)  
(13:53) - tfr42 joined  
(13:55) - tfr joined  
(14:05) - copierrj joined  
(14:05) - julianzz98 joined  
(14:22) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1610  
(14:22) &lt;log-bot&gt;deegree3#1610 Make XmlEditorBean.fileName attribute relative to workspace root  
(14:22) &lt;log-bot&gt;deegree3#1610  copierrj wants to merge 1 commits (5 files) from deegree:fix_356  
(14:22) &lt;log-bot&gt;deegree3#1610  build success at 2023-12-01 11:29 see https://buildserver.deegree.org/job/pull-request/job/PR-1610/2/display/redirect  
(14:25) &lt;julianzz98&gt;+1  
(14:25) - stenger joined  
(14:53) &lt;julianzz98&gt;Is https://github.com/deegree/deegree3/issues/470 obsolete?  
(14:53) &lt;log-bot&gt;deegree3#470 handbook: restructure for better comprehensibility [enhancement,documentation]  
(14:53) &lt;log-bot&gt;deegree3#470  bierett opened this issue on 2015-01-10 14:31 * updated 2018-04-07 10:43 * 0 comments  
(15:11) - tfr quit (Ping timeout: 245 seconds)  
(15:11) - tfr42 quit (Ping timeout: 260 seconds)  
(15:16) - tfr42 joined  
(15:16) - tfr joined  
(15:26) &lt;copierrj&gt;could we vote on https://github.com/deegree/deegree3/pull/1610 ?  
(15:26) &lt;log-bot&gt;deegree3#1610 Make XmlEditorBean.fileName attribute relative to workspace root  
(15:26) &lt;log-bot&gt;deegree3#1610  copierrj wants to merge 1 commits (5 files) from deegree:fix_356  
(15:26) &lt;log-bot&gt;deegree3#1610  build success at 2023-12-01 13:55 see https://buildserver.deegree.org/job/pull-request/job/PR-1610/3/display/redirect  
(15:32) &lt;StephanR&gt;+1  
(15:32) &lt;stenger&gt;+1  
(15:33) - LynG joined  
(15:33) &lt;tfr&gt;+1  
(15:33) &lt;copierrj&gt;+1  
(15:34) &lt;StephanR&gt;merged  
(15:35) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1607  
(15:35) &lt;log-bot&gt;deegree3#1607 Remove remnants of Generic OGC Web Service Client and layer preview [bug,ready,console]  
(15:35) &lt;log-bot&gt;deegree3#1607  julianzz98 wants to merge 1 commits (3 files) from lat-lon:removeConsoleRemnants  
(15:35) &lt;log-bot&gt;deegree3#1607  build success at 2023-12-01 11:56 see https://buildserver.deegree.org/job/pull-request/job/PR-1607/2/display/redirect  
(15:35) &lt;copierrj&gt;+1  
(15:35) &lt;StephanR&gt;+1  
(15:36) &lt;stenger&gt;+1  
(15:36) &lt;tfr&gt;+1  
(15:36) &lt;StephanR&gt;merged  
(15:36) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1612  
(15:36) &lt;log-bot&gt;deegree3#1612 Remove trailing spaces, fix links, declare fields of enums as final and remove final modifiers from private methods  
(15:36) &lt;log-bot&gt;deegree3#1612  dstenger wants to merge 4 commits (46 files) from lat-lon:cleanUp  
(15:36) &lt;log-bot&gt;deegree3#1612  build success at 2023-12-01 13:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1612/1/display/redirect  
(15:38) &lt;copierrj&gt;+1  
(15:38) &lt;stenger&gt;+1  
(15:38) &lt;StephanR&gt;+1  
(15:39) &lt;tfr&gt;+1  
(15:39) &lt;StephanR&gt;merged  
(15:40) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1609  
(15:40) &lt;log-bot&gt;deegree3#1609 Remove Jersey dependency and migrate WPS WSDL functionality to ResourcesServlet [dependencies]  
(15:40) &lt;log-bot&gt;deegree3#1609  dstenger wants to merge 1 commits (6 files) from lat-lon:removeJersey  
(15:40) &lt;log-bot&gt;deegree3#1609  build success at 2023-12-01 11:55 see https://buildserver.deegree.org/job/pull-request/job/PR-1609/2/display/redirect  
(15:42) &lt;StephanR&gt;+1  
(15:42) &lt;copierrj&gt;+--0  
(15:43) &lt;tfr&gt;+1  
(15:44) &lt;StephanR&gt;merged  
(15:46) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1613  
(15:46) &lt;log-bot&gt;deegree3#1613 Remove unnecessary semicolons, obsolete null checks and redundant local variables  
(15:46) &lt;log-bot&gt;deegree3#1613  dstenger wants to merge 3 commits (107 files) from lat-lon:cleanUp2  
(15:50) &lt;tfr&gt;PR #1613 has not been built  
(15:51) &lt;tfr&gt;we have to wait for Jenkins beeing done  
(15:51) &lt;stenger&gt;+1  
(15:51) &lt;copierrj&gt;+1  
(16:13) &lt;tfr&gt;+1  
(16:14) &lt;StephanR&gt;+1  
(16:14) &lt;StephanR&gt;merged  
(16:17) &lt;tfr&gt;Shall we prepare a bugfix version 3.5.5?  
(16:18) &lt;copierrj&gt;+1  
(16:18) &lt;tfr&gt;+1  
(16:22) &lt;stenger&gt;+1  
(16:23) - LynG quit (Ping timeout: 250 seconds)  
(16:23) &lt;tfr&gt;Release pipeline has been started for bugfix rel.ver. https://buildserver.deegree.org/job/deegree-3.5-release-pipeline/   
(16:25) &lt;tfr&gt;An other PR for deegree OGCAPI to run the pipeline  
(16:25) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/111  
(16:25) &lt;log-bot&gt;deegree-ogcapi#111 Removed deploy step from pipeline [build]  
(16:25) &lt;log-bot&gt;deegree-ogcapi#111  tfr42 wants to merge 1 commits (2 files) from deegree:removeBuildStepFromJenkinsfile  
(16:25) &lt;log-bot&gt;deegree-ogcapi#111  build success at 2023-12-01 13:32 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-111/1/display/redirect  
(16:32) &lt;copierrj&gt;+1  
(16:32) &lt;StephanR&gt;+1  
(16:33) &lt;tfr&gt;+1  
(16:33) &lt;StephanR&gt;merged  
(16:34) &lt;stenger&gt;+1  
(16:35) &lt;tfr&gt;So we are ready to prepare release version 1.3.0 of deegree OGCAPI  
(16:35) &lt;copierrj&gt;+1  
(16:35) &lt;stenger&gt;+1  
(16:35) &lt;tfr&gt;+1  
(16:35) &lt;StephanR&gt;+1  
(16:35) &lt;julianzz98&gt;+1  
(16:36) &lt;tfr&gt;Cool, than I will put the job into the build queue  
(16:53) &lt;StephanR&gt;Proposal to branch of 3.5-main after the release finished ?  
(16:53) &lt;StephanR&gt;Please vote:  
(16:53) &lt;copierrj&gt;+1  
(16:53) &lt;StephanR&gt;+1  
(16:54) &lt;tfr&gt;+1  
(16:54) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1605  
(16:54) &lt;log-bot&gt;deegree3#1605 Change dependencies to Jakarta EE libraries [in progress,dependencies,core]  
(16:54) &lt;log-bot&gt;deegree3#1605  stephanr wants to merge 17 commits (182 files) from gritGmbH:enhancement/jakarta-jaxb-40  
(16:54) &lt;log-bot&gt;deegree3#1605  build success at 2023-12-01 15:52 see https://buildserver.deegree.org/job/pull-request/job/PR-1605/10/display/redirect  
(16:54) &lt;StephanR&gt;It should be merged into main after the split of 3.5-main  
(16:54) &lt;copierrj&gt;+1  
(16:54) &lt;StephanR&gt;+1  
(16:55) - copierrj quit (Quit: Client closed)  
(16:55) &lt;tfr&gt;+1  
(16:55) &lt;stenger&gt;+1  
(16:57) &lt;tfr&gt;build for 3.5.5 will take approx 25 minutes to complete  
(17:23) &lt;tfr&gt;build job completed  
(17:24) &lt;StephanR&gt;Branch 3.5-main created  
(17:29) - julianzz98 quit (Quit: Client closed)  
(17:37) - stenger quit (Ping timeout: 250 seconds)  
(17:52) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1605  
(17:52) &lt;log-bot&gt;deegree3#1605 CLOSED NOT-MERGEABLE Change dependencies to Jakarta EE libraries [ready,hard,dependencies,core]  
(17:52) &lt;log-bot&gt;deegree3#1605  stephanr wants to merge 17 commits (182 files) from gritGmbH:enhancement/jakarta-jaxb-40  
(17:52) &lt;log-bot&gt;deegree3#1605  build pending at 2023-12-01 16:47 see https://buildserver.deegree.org/job/pull-request/job/PR-1605/display/redirect  
(17:52) &lt;tfr&gt;merged  
(18:09) &lt;StephanR&gt;To solve our release issues with ogcapi i would suggest to create a new ssh-key only for accessing the ogcapi repository  
(18:09) &lt;StephanR&gt;A name could be jenkins-ogcapi  
(18:09) &lt;StephanR&gt;+1  
