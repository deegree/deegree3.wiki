# Meeting Minutes 2024-06-05 (Code Sprint BaseStack Dortmund - Day 3)

(10:13) &lt;tfr42&gt; Hi and good morning. Welcome to the third and last day of the deegree community code sprint.  
(10:14) &lt;tfr42&gt; Tweets sent  
(10:14) &lt;tfr42&gt; https://x.com/deegree_org/status/1798302029875724678   
(10:15) &lt;tfr42&gt; https://x.com/deegree_org/status/1798625462220173812  
(10:15) &lt;tfr42&gt; https://x.com/deegree_org/status/1798990537003032952   
(10:45) &lt;tfr42&gt; new milestone for deegree 3.7 created https://github.com/deegree/deegree3/milestones   
(11:05) &lt;tfr42&gt;Please vote for the Spring upgrade as documented in https://github.com/deegree/deegree3/issues/1690  
(11:05) &lt;log-bot_&gt;deegree3#1690 Migrate Spring, Spring Boot and Spring Batch [dependencies]  
(11:05) &lt;log-bot_&gt;deegree3#1690  lgoltz opened this issue on 2024-06-05 09:19 * updated 2024-06-05 09:20 * 0 comments  
(11:05) - lyn joined  
(11:06) - copierrj joined  
(11:06) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1690  
(11:06) - lyn is now known as Guest7984  
(11:06) - Guest7984 is now known as lyng  
(11:06) &lt;tfr42&gt;Please vote for the Spring upgrade as documented in issue #1690 which will go into deegree version 3.6  
(11:07) &lt;stenger&gt;+1  
(11:07) &lt;tfr42&gt;+1  
(11:07) &lt;copierrj&gt;+1  
(11:07) &lt;StephanR&gt;+1  
(11:07) &lt;lyng&gt;+1  
(11:12) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1703  
(11:12) &lt;log-bot_&gt;deegree3#1703 Console fixes [bug,console]  
(11:12) &lt;log-bot_&gt;deegree3#1703  copierrj wants to merge 5 commits (11 files) from copierrj:console_fixes  
(11:12) &lt;log-bot_&gt;deegree3#1703  build success at 2024-06-06 17:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1703/2/display/redirect  
(11:20) &lt;tfr42&gt;+1  
(11:20) &lt;StephanR&gt;+1  
(11:20) &lt;stenger&gt;+1  
(11:21) &lt;copierrj&gt;+1  
(11:21) &lt;lyng&gt;+1  
(11:21) &lt;StephanR&gt;merged  
(11:21) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1684  
(11:21) &lt;log-bot_&gt;deegree3#1684 Bump org.xmlunit:xmlunit-core from 2.9.1 to 2.10.0 [dependencies]  
(11:21) &lt;log-bot_&gt;deegree3#1684  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.xmlunit-xmlunit-core-2.10.0  
(11:21) &lt;log-bot_&gt;deegree3#1684  build success at 2024-06-06 15:41 see https://buildserver.deegree.org/job/pull-request/job/PR-1684/6/display/redirect  
(11:22) &lt;stenger&gt;+1  
(11:23) &lt;copierrj&gt;+1  
(11:23) &lt;lyng&gt;+1  
(11:23) &lt;tfr42&gt;+1  
(11:23) &lt;StephanR&gt;+1  
(11:23) &lt;StephanR&gt;merged  
(11:29) - jmckenna joined  
(11:33) - jmckenna quit (Ping timeout: 255 seconds)  
(11:48) - jmckenna joined  
(11:53) - jmckenna quit (Ping timeout: 268 seconds)  
(11:54) &lt;copierrj&gt;https://github.com/deegree/infrastructure/pull/96  
(11:56) &lt;lyng&gt;+1  
(11:57) &lt;StephanR&gt;+1  
(11:59) &lt;tfr42&gt;+1  
(11:59) &lt;copierrj&gt;+1  
(12:00) - stenger quit (Quit: Client closed)  
(12:00) - stenger joined  
(12:00) &lt;stenger&gt;+1  
(12:00) &lt;StephanR&gt;merged  
(12:00) - jmckenna joined  
(12:02) - lyng quit (Quit: Client closed)  
(12:29) &lt;StephanR&gt;Update to central, including kernel, are now applied and the vm also rebooted  
(12:32) &lt;StephanR&gt;Chatlog form yesterday is also added to the wiki  
(12:36) - log-bot_ quit (Ping timeout: 246 seconds)  
(12:39) &lt;tfr42&gt;After the upgrade to Jenkins running on Java 17 the Jenkins plugins require an update  
(12:39) - log-bot joined  
(12:39) &lt;tfr42&gt;currently updating Plugins  and restarting Jenkins  
(12:40) &lt;copierrj&gt;anybody any opinions regarding this: https://github.com/deegree/deegree3/compare/main...copierrj:deegree3:upgrade_imagioio_plugins?expand=1  
(12:45) &lt;StephanR&gt;Are there problematic references to javax.* or are there wrong dependencies defined ?  
(12:49) &lt;copierrj&gt;we already switched to the jakarta variants of these dependencies  
(12:49) &lt;copierrj&gt;not sure if excluding these dependencies makes sense as it possibly / probably breaks stuff  
(12:59) &lt;copierrj&gt;jaxb seems to be used by the tiff plugin: https://github.com/geosolutions-it/imageio-ext/blob/76f0635e9ec5fe6ca67e1de96bd0ed38225b3e0a/plugin/tiff/src/main/java/it/geosolutions/imageioimpl/plugins/tiff/gdal/GDALMetadataParser.java#L25  
(13:04) - jmckenna quit (Quit: leaving, ciao! 💤😴)  
(13:19) - lyn joined  
(13:20) - lyn is now known as lyng  
(13:22) - lyng quit (Client Quit)  
(13:23) - copierrj quit (Quit: Client closed)  
(13:34) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1708  
(13:34) &lt;log-bot&gt;deegree3#1708 Changing format of password stored in console.pw to UNIX crypt extended format [enhancement,Breaking]  
(13:34) &lt;log-bot&gt;deegree3#1708  tfr42 wants to merge 2 commits (6 files) from lat-lon:feature/improveConsolePwdEncryption-1616  
(13:34) &lt;log-bot&gt;deegree3#1708  build success at 2024-06-07 11:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1708/1/display/redirect  
(13:34) - lyn joined  
(13:34) - lyn is now known as lyng  
(13:34) - copierrj joined  
(13:34) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1708  
(13:34) &lt;tfr42&gt;Please note: the PR #1708 introduces a breaking change  
(13:36) &lt;StephanR&gt;+1  
(13:36) &lt;copierrj&gt;+1  
(13:36) &lt;lyng&gt;+1  
(13:37) &lt;tfr42&gt;+1  
(13:40) &lt;stenger&gt;+1  
(13:40) &lt;StephanR&gt;merged  
(13:40) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1707  
(13:40) &lt;log-bot&gt;deegree3#1707 Upgrade Jenkinsfile  to temurin 17 / Java 17 [dependencies,CI and build]  
(13:40) &lt;log-bot&gt;deegree3#1707  stephanr wants to merge 1 commits (1 files) from deegree:upgrade-to-temurin-17  
(13:40) &lt;log-bot&gt;deegree3#1707  build success at 2024-06-07 11:17 see https://buildserver.deegree.org/job/pull-request/job/PR-1707/2/display/redirect  
(13:44) &lt;stenger&gt;+1  
(13:44) &lt;StephanR&gt;+1  
(13:44) &lt;lyng&gt;+1  
(13:44) &lt;tfr42&gt;+1  
(13:44) &lt;copierrj&gt;+1  
(13:45) &lt;tfr42&gt;merged  
(13:45) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1704  
(13:45) &lt;log-bot&gt;deegree3#1704 Create new module deegree-core-test-logging, add test-logging dependencies and remove log4j2.properties in test modules  
(13:45) &lt;log-bot&gt;deegree3#1704  dstenger wants to merge 5 commits (53 files) from lat-lon:enableTestLogging-1606  
(13:45) &lt;log-bot&gt;deegree3#1704  build success at 2024-06-07 11:12 see https://buildserver.deegree.org/job/pull-request/job/PR-1704/5/display/redirect  
(13:49) &lt;StephanR&gt;+1  
(13:50) &lt;copierrj&gt;+1  
(13:51) &lt;lyng&gt;+1  
(13:55) &lt;tfr42&gt;+1  
(13:55) &lt;stenger&gt;+1  
(13:56) &lt;StephanR&gt;merged  
(14:12) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1709  
(14:12) &lt;log-bot&gt;deegree3#1709 Fix some faces errors  
(14:12) &lt;log-bot&gt;deegree3#1709  copierrj wants to merge 3 commits (3 files) from deegree:fix_faces_errors  
(14:21) - stenger quit (Quit: Client closed)  
(14:21) - stenger joined  
(14:34) - stenger quit (Quit: Client closed)  
(14:38) - stenger joined  
(14:44) - copierrj quit (Quit: Client closed)  
(14:52) - tfr42 quit (Ping timeout: 264 seconds)  
(15:00) - tfr42 joined  
(15:13) &lt;tfr42&gt;Simple PR removing the  unused maven property deegree.module.status https://github.com/deegree/deegree3/pull/1711  
(15:13) &lt;log-bot&gt;deegree3#1711 Removed the unmaintained and unused deegree.module.status property [enhancement,CI and build]  
(15:13) &lt;log-bot&gt;deegree3#1711  tfr42 wants to merge 1 commits (49 files) from lat-lon:fix/removedUnusedModuleStatus  
(15:23) &lt;lyng&gt;+1  
(15:23) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1709  
(15:23) &lt;log-bot&gt;deegree3#1709 Fix some faces errors  
(15:23) &lt;log-bot&gt;deegree3#1709  copierrj wants to merge 3 commits (3 files) from deegree:fix_faces_errors  
(15:23) &lt;log-bot&gt;deegree3#1709  build success at 2024-06-07 12:25 see https://buildserver.deegree.org/job/pull-request/job/PR-1709/1/display/redirect  
(15:24) - copierrj joined  
(15:24) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1709  
(15:25) &lt;StephanR&gt;+1  
(15:27) &lt;lyng&gt;+1  
(15:28) &lt;copierrj&gt;+1  
(15:28) &lt;stenger&gt;+1  
(15:33) &lt;tfr42&gt;+1  
(15:34) - copierrj quit (Quit: Client closed)  
(15:34) &lt;StephanR&gt;merged  
(15:34) - copierrj joined  
(15:34) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1711  
(15:34) &lt;log-bot&gt;deegree3#1711 Removed the unmaintained and unused deegree.module.status property [enhancement,CI and build]  
(15:34) &lt;log-bot&gt;deegree3#1711  tfr42 wants to merge 1 commits (49 files) from lat-lon:fix/removedUnusedModuleStatus  
(15:34) &lt;log-bot&gt;deegree3#1711  build pending at 2024-06-07 13:34 see https://buildserver.deegree.org/job/pull-request/job/PR-1711/display/redirect  
(15:34) &lt;tfr42&gt;+1  
(15:34) &lt;lyng&gt;+1  
(15:34) &lt;copierrj&gt;+1  
(15:35) &lt;StephanR&gt;+1  
(15:35) &lt;stenger&gt;+1  
(15:36) &lt;StephanR&gt;merged  
(15:36) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1710  
(15:36) &lt;log-bot&gt;deegree3#1710 Upgrading Spring, Spring Boot and Spring Batch [dependencies]  
(15:36) &lt;log-bot&gt;deegree3#1710  lgoltz wants to merge 1 commits (17 files) from lat-lon:migrateSpring-1690  
(15:36) &lt;log-bot&gt;deegree3#1710  build pending at 2024-06-07 13:34 see https://buildserver.deegree.org/job/pull-request/job/PR-1710/display/redirect  
(15:36) &lt;StephanR&gt;CI Job was successful at https://buildserver.deegree.org/blue/organizations/jenkins/pull-request/detail/PR-1710/1/pipeline  
(15:43) &lt;stenger&gt;+1  
(15:44) &lt;StephanR&gt;+1  
(15:45) &lt;copierrj&gt;+1  
(15:45) &lt;lyng&gt;+1  
(15:46) &lt;tfr42&gt;+1  
(15:47) &lt;StephanR&gt;merged  
(15:49) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/1683  
(15:49) &lt;log-bot&gt;deegree3#1683 Enhance documentation about deegree reference implementation [documentation]  
(15:49) &lt;log-bot&gt;deegree3#1683  dstenger opened this issue on 2024-04-29 11:11 * updated 2024-06-07 13:31 * 1 comments  
(16:01) &lt;tfr42&gt;+1  
(16:01) &lt;StephanR&gt;+1  
(16:02) &lt;stenger&gt;+1  
(16:02) &lt;copierrj&gt;+1  
(16:03) &lt;stenger&gt;Issue was closed.  
(16:15) &lt;tfr42&gt;What about preparing bugfix version 3.5.8?   
(16:15) &lt;tfr42&gt;https://github.com/deegree/deegree3/milestone/76  
(16:15) &lt;tfr42&gt;Your vote please....  
(16:15) &lt;stenger&gt;+1  
(16:15) &lt;StephanR&gt;+1  
(16:15) &lt;copierrj&gt;+1  
(16:19) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1705  
(16:19) &lt;log-bot&gt;deegree3#1705 Change logging framwork from log4j2 to logback [dependencies,core]  
(16:19) &lt;log-bot&gt;deegree3#1705  stephanr wants to merge 6 commits (14 files) from gritGmbH:enhancement/change-logging-to-logback  
(16:19) &lt;log-bot&gt;deegree3#1705  build pending at 2024-06-07 14:15 see https://buildserver.deegree.org/job/pull-request/job/PR-1705/6/display/redirect  
(16:28) - lyng quit (Ping timeout: 250 seconds)  
(16:51) &lt;StephanR&gt;needs to be postponed  
(16:52) &lt;StephanR&gt;seems to be broken after previous pull requests were made  
(16:53) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1713  
(16:53) &lt;log-bot&gt;deegree3#1713 Fixed workspace download in admin console [bug,console]  
(16:53) &lt;log-bot&gt;deegree3#1713  copierrj wants to merge 1 commits (1 files) from copierrj:fix_workspace_download  
(16:53) &lt;log-bot&gt;deegree3#1713  build pending at 2024-06-07 14:36 see https://buildserver.deegree.org/job/pull-request/job/PR-1713/display/redirect  
(16:53) &lt;tfr42&gt;+1  
(16:54) &lt;stenger&gt;+1  
(16:54) &lt;copierrj&gt;+1  
(16:58) &lt;StephanR&gt;+1  
(16:58) &lt;StephanR&gt;merged  
(16:58) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1386  
(16:58) &lt;log-bot&gt;deegree3#1386 Replace @Tool annotations and remove outdated tools [TMC discussion,tools]  
(16:58) &lt;log-bot&gt;deegree3#1386  lgoltz opened this issue on 2022-09-17 16:35 * updated 2024-06-05 11:49 * 2 comments  
(17:00) &lt;StephanR&gt;I would suggest to close the issuee, as the @Tool annotation is currently in use again  
(17:00) &lt;StephanR&gt;Your votes or remarks on this ...  
(17:01) &lt;tfr42&gt;+1  
(17:01) &lt;StephanR&gt;+1  
(17:02) &lt;stenger&gt;+1  
(17:02) &lt;copierrj&gt;+1  
(17:02) &lt;StephanR&gt;closed  
(17:05) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1551  
(17:05) &lt;log-bot&gt;deegree3#1551 Adjust example configuration for the service metadata [enhancement,easy,console]  
(17:05) &lt;log-bot&gt;deegree3#1551  julianzz98 opened this issue on 2023-07-26 15:34 * updated 2023-11-09 13:59 * 0 comments  
(17:05) &lt;tfr42&gt;+1  
(17:10) &lt;tfr42&gt;For fictitious purposes we should use the numbers, for example, +1 206 555 0100 - +1 206 555 0199  
(17:11) &lt;tfr42&gt;or similar in the UK +44 113 496 0000 - +44 113 496 0999  
(17:11) &lt;StephanR&gt;For Germany there are some defined in https://www.bundesnetzagentur.de/SharedDocs/Downloads/DE/Sachgebiete/Telekommunikation/Unternehmen_Institutionen/Nummerierung/Rufnummern/Mittlg148_2021.pdf?__blob=publicationFile&v=1  
(17:14) &lt;StephanR&gt;So for berlin a number would be +49 30 23125 125  
