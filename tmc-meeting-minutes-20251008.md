# TMC Meeting Minutes 2025-10-08

(16:58) &lt;copierrj&gt;hi  
(16:58) &lt;StephanR&gt;Hi  
(16:59) &lt;StephanR&gt;https://meet.google.com/wrv-wmob-raj  
(17:00) - dstenger joined  
(17:00) &lt;dstenger&gt;Hi  
(17:00) &lt;StephanR&gt;https://meet.google.com/wrv-wmob-raj  
(17:00) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;Meeting minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250917  
(17:04) - tfr42 joined  
(17:04) &lt;tfr42&gt;Hi  
(17:04) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/wrv-wmob-raj  
(17:04) - julianzz98 joined  
(17:04) &lt;julianzz98&gt;hi  
(17:04) &lt;julianzz98&gt;hi  
(17:04) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/wrv-wmob-raj  
(17:05) &lt;julianzz98&gt;Sorry I had IRC problems  
(17:08) - tfr42 quit (Client Quit)  
(17:09) - tfr42 joined  
(17:09) &lt;tfr42&gt;Chat log from last meeting  
(17:09) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250917  
(17:09) &lt;tfr42&gt;Any open task from last meeting?  
(17:10) &lt;dstenger&gt;Leftover from last meeting was the license issue with primefaces  
(17:10) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1868  
(17:10) &lt;log-bot&gt;deegree3#1868 Upgrade Primefaces to version 15 with community support [contributions welcome,funding welcome,console,dependencies]  
(17:10) &lt;log-bot&gt;deegree3#1868  tfr42 opened this issue on 2025-09-09 15:14 * updated 2025-09-18 18:06 * 2 comments  
(17:12) &lt;tfr42&gt;We have a working branch https://github.com/lat-lon/deegree3/tree/fix/upgradePrimeFacesToNonLTS-1868  
(17:12) &lt;tfr42&gt;The changes on this branch are not breaking the functionality  
(17:13) &lt;tfr42&gt;but the look and feel of the UI is a little bit ugly  
(17:19) &lt;tfr42&gt;Next topic  
(17:19) &lt;tfr42&gt;Code Sprint  
(17:20) &lt;tfr42&gt;The request for funding has been sent to the FOSSGIS e.V.  
(17:20) &lt;tfr42&gt;https://www.fossgis.de/wiki/F%C3%B6rderantr%C3%A4ge/deegree_Code_Sprint_2025  
(17:22) &lt;tfr42&gt;We do have a reservation  
(17:22) &lt;tfr42&gt;at the UPH in Essen from 15. - 17.10.2025  
(17:25) &lt;tfr42&gt;we do meet on Wednesday 10:00 CEST  
(17:28) - copierrj quit (Quit: Client closed)  
(17:30) - copierrj joined  
(17:30) &lt;tfr42&gt;Please organise accommodation and travel on your own  
(17:31) &lt;tfr42&gt;Next topic  
(17:31) &lt;copierrj&gt;https://github.com/deegree/deegree3/issues/1871  
(17:31) &lt;log-bot&gt;deegree3#1871 Unresolvable transitive dependency [TMC discussion]  
(17:31) &lt;log-bot&gt;deegree3#1871  copierrj opened this issue on 2025-10-04 12:49 * updated 2025-10-04 12:50 * 0 comments  
(17:42) &lt;dstenger&gt;I added the issues previously discussed to code sprint project board. Also, I added this issue https://github.com/deegree/deegree3/issues/1320.  
(17:42) &lt;log-bot&gt;deegree3#1320 Skinny deegree web service WAR [contributions welcome,console,rest-api]  
(17:42) &lt;log-bot&gt;deegree3#1320  tfr42 opened this issue on 2022-05-12 10:06 * updated 2025-02-05 17:11 * 1 comments  
(17:44) &lt;tfr42&gt;There is one PR for ogcapi  
(17:44) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/175  
(17:44) &lt;log-bot&gt;deegree-ogcapi#175 Upgrading Jenkinsfile build pipeline to JDK 17 [build]  
(17:44) &lt;log-bot&gt;deegree-ogcapi#175  tfr42 wants to merge 2 commits (1 files) from deegree:feature/prepareJdk17-146  
(17:44) &lt;log-bot&gt;deegree-ogcapi#175  build success at 2025-09-24 10:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-175/2/display/redirect  
(17:45) &lt;StephanR&gt;+1  
(17:45) &lt;copierrj&gt;+1  
(17:46) &lt;tfr42&gt;+1  
(17:46) &lt;copierrj&gt;merged  
(17:47) &lt;tfr42&gt;Next PR is https://github.com/deegree/deegree-ogcapi/pull/174  
(17:47) &lt;log-bot&gt;deegree-ogcapi#174 Migrate to JakartaEE 10 API [dependencies,build,java]  
(17:47) &lt;log-bot&gt;deegree-ogcapi#174  tfr42 wants to merge 8 commits (116 files) from lat-lon:feature/migrateToJakartaEE-146  
(17:47) &lt;log-bot&gt;deegree-ogcapi#174  build pending at 2025-10-08 15:47 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-174/4/display/redirect  
(17:47) &lt;tfr42&gt;which is currently building...  
(17:48) &lt;tfr42&gt;may be you can talk about it  
(17:49) &lt;tfr42&gt;but the unit tests failed in the build job  
(17:50) &lt;tfr42&gt;https://buildserver.deegree.org/view/deegree-ogcapi/job/ogcapi-pr/view/change-requests/job/PR-174/4/console  
(17:50) &lt;tfr42&gt;so we have to postpone it  
(17:53) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/1706  
(17:53) &lt;log-bot&gt;deegree3#1706 Preparing next release version (deegree webservices 3.7) [TMC discussion]  
(17:53) &lt;log-bot&gt;deegree3#1706  tfr42 opened this issue on 2024-06-07 08:41 * updated 2025-05-28 16:39 * 0 comments  
(17:56) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1849 and https://github.com/deegree/deegree3/pull/1850 (backport 3.5)  
(17:56) &lt;log-bot&gt;deegree3#1849 Fixes nil properties in GeoJSON (3.6) [bug,WFS,OGCAPI,core]  
(17:56) &lt;log-bot&gt;deegree3#1849  lgoltz wants to merge 2 commits (2 files) from lat-lon:fix/nilPropertiesGeoJson-512-3.6  
(17:56) &lt;log-bot&gt;deegree3#1849  build success at 2025-09-17 17:19 see https://buildserver.deegree.org/job/pull-request/job/PR-1849/8/display/redirect  
(17:56) &lt;log-bot&gt;deegree3#1850  Fixes nil properties in GeoJSON (3.5) [bug,under review,WFS,OGCAPI,core]  
(17:56) &lt;log-bot&gt;deegree3#1850  lgoltz wants to merge 2 commits (2 files) from lat-lon:fix/nilPropertiesGeoJson-512-3.5  
(17:56) &lt;log-bot&gt;deegree3#1850  build success at 2025-09-17 17:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1850/7/display/redirect  
(17:58) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1870  
(17:58) &lt;log-bot&gt;deegree3#1870   Upgraded maven dependencies  to latest version [dependencies]  
(17:58) &lt;log-bot&gt;deegree3#1870  lgoltz wants to merge 2 commits (1 files) from lat-lon:fix/upgradeDependencies-3.6-XPLANBOX-4278  
(17:58) &lt;log-bot&gt;deegree3#1870  build success at 2025-10-06 10:42 see https://buildserver.deegree.org/job/pull-request/job/PR-1870/2/display/redirect  
(17:58) &lt;copierrj&gt;+1  
(17:58) &lt;julianzz98&gt;+1  
(17:59) - tfr42 quit (Ping timeout: 250 seconds)  
(17:59) &lt;StephanR&gt;+1  
(17:59) &lt;copierrj&gt;merged  
(18:00) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1869  
(18:00) &lt;log-bot&gt;deegree3#1869 NOT-MERGEABLE Upgraded GDAL to 3.11.0 and updated documentation [documentation,WMS,dependencies,core]  
(18:00) &lt;log-bot&gt;deegree3#1869  tfr42 wants to merge 1 commits (2 files) from lat-lon:fix/upgradeGdal-1415  
(18:00) &lt;log-bot&gt;deegree3#1869  build success at 2025-09-29 22:36 see https://buildserver.deegree.org/job/pull-request/job/PR-1869/1/display/redirect  
(18:18) &lt;dstenger&gt;+1 (however, we might discuss this topic at the code sprint again)  
(18:18) &lt;copierrj&gt;+1  
(18:18) &lt;StephanR&gt;+1 (no strong opinion on this, as no lts distro suplies jni bindings)  
(18:18) &lt;julianzz98&gt;+  
(18:18) &lt;julianzz98&gt;1  
(18:19) &lt;copierrj&gt;merged  
(18:21) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1872  
(18:21) &lt;log-bot&gt;deegree3#1872 Upgrade Maven wrapper [CI and build]  
(18:21) &lt;log-bot&gt;deegree3#1872  copierrj wants to merge 1 commits (1 files) from copierrj:upgrade_maven_wrapper  
(18:21) &lt;log-bot&gt;deegree3#1872  build pending at 2025-10-08 16:17 see https://buildserver.deegree.org/job/pull-request/job/PR-1872/display/redirect  
(18:21) &lt;copierrj&gt;+1  
(18:21) &lt;dstenger&gt;+1  
(18:22) &lt;StephanR&gt;+1  
(18:22) &lt;julianzz98&gt;+1  
(18:24) &lt;dstenger&gt;https://maven.apache.org/whatsnewinmaven4.html  
(18:32) &lt;dstenger&gt;New issue for idea of closing stuck pull requests automatically: https://github.com/deegree/deegree3/issues/1874  
(18:32) &lt;log-bot&gt;deegree3#1874 Instroduce automated mechanism closing stuck pull requests  
(18:32) &lt;log-bot&gt;deegree3#1874  dstenger opened this issue on 2025-10-08 16:31 * updated 2025-10-08 16:31 * 0 comments  
(18:32) &lt;StephanR&gt;great  
(18:32) &lt;copierrj&gt;https://github.com/actions/stale  
(18:33) &lt;julianzz98&gt;my google meets is bugged - cant talk  
(18:33) &lt;julianzz98&gt;but its fine  
(18:34) &lt;julianzz98&gt;I have a popup and cant click anything xd  
(18:35) &lt;dstenger&gt;See you at the code sprint next week then!  
(18:35) &lt;julianzz98&gt;See you! Excited!!  
(18:37) &lt;julianzz98&gt;Bye!  
(18:37) &lt;copierrj&gt;bye  
(18:37) &lt;StephanR&gt;Bye  
(18:38) &lt;dstenger&gt;Bye  
