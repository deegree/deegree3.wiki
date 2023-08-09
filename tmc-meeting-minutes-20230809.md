# Meeting Minutes 2023-08-09

(17:00) &lt;stenger&gt;Hi  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;tfr&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/wmv-epyi-jxt  
(17:05) &lt;tfr&gt;Chat log from last meeting  
(17:05) &lt;StephanR&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230726  
(17:07) &lt;tfr&gt;Any open actions from last meeting?  
(17:09) &lt;tfr&gt;No open tasks.  
(17:10) &lt;tfr&gt;What is on our agenda for today?  
(17:12) &lt;tfr&gt;PR for deegree main repo  
(17:12) &lt;tfr&gt;PR for deegree OGC API  
(17:13) &lt;StephanR&gt;Decide if we should disable twitter/X on the website ?  
(17:13) &lt;stenger&gt;Issues of deegree main repo  
(17:14) &lt;tfr&gt;Open question from user, https://github.com/deegree/deegree3/issues/1536  
(17:14) &lt;log-bot&gt;deegree3#1536 WFS based on PostgreSQL creates corrupted Geometries [WFS]  
(17:14) &lt;log-bot&gt;deegree3#1536  manuelkauder opened this issue on 2023-06-30 11:37 * updated 2023-07-12 15:14 * 0 comments  
(17:17) &lt;tfr&gt;Any ideas to issue #1536?  
(17:26) &lt;StephanR&gt;I would suggest to ask for the source geometry in WKT format to check if the source is already problematic  
(17:27) &lt;tfr&gt;Answer added to issue  
(17:29) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/1492  
(17:29) &lt;log-bot&gt;deegree3#1492 Example template of type 'RemoteWMTS' contains invalid WMTS reference  [bug,console]  
(17:29) &lt;log-bot&gt;deegree3#1492  lgoltz opened this issue on 2023-05-11 08:58 * updated 2023-06-19 10:02 * 1 comments  
(17:31) &lt;tfr&gt;MY proposal is to use one of the WMTS provided by the german BKG  
(17:32) &lt;tfr&gt;disable twitter/X on the website  
(17:32) &lt;tfr&gt;+1  
(17:32) &lt;stenger&gt;+1  
(17:32) &lt;StephanR&gt;+1  
(17:33) &lt;tfr&gt;Any volunteers to adjust the website?  
(17:33) &lt;StephanR&gt;Reason for this request is, that at least currently no free access is available  
(17:33) &lt;StephanR&gt;I will include this in the changes for the OGC badge  
(17:34) &lt;tfr&gt;Thanks  
(17:35) &lt;tfr&gt;LEt's start with a PR for deegree OGC API to get the CI job back to green  
(17:35) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/104  
(17:35) &lt;log-bot&gt;deegree-ogcapi#104 Use deegree core version 3.5.0 [enhancement,dependencies]  
(17:35) &lt;log-bot&gt;deegree-ogcapi#104  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/deegree35Version  
(17:35) &lt;log-bot&gt;deegree-ogcapi#104  build success at 2023-08-07 14:22 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-104/1/display/redirect  
(17:36) &lt;stenger&gt;+1  
(17:36) &lt;StephanR&gt;+1  
(17:36) &lt;tfr&gt;+1  
(17:36) &lt;StephanR&gt;merged  
(17:37) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1538  
(17:37) &lt;log-bot&gt;deegree3#1538 Removed SMIL 2.0 namespaces from appNamespaces to avoid wrapper schema  
(17:37) &lt;log-bot&gt;deegree3#1538  lgoltz wants to merge 2 commits (2 files) from lat-lon:avoidWrapperSchema--171-1537  
(17:37) &lt;log-bot&gt;deegree3#1538  build success at 2023-07-13 11:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1538/6/display/redirect  
(17:38) &lt;StephanR&gt;+1  
(17:38) &lt;stenger&gt;+1  
(17:38) &lt;tfr&gt;+1  
(17:39) &lt;StephanR&gt;merged  
(17:39) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1207  
(17:39) &lt;log-bot&gt;deegree3#1207 NOT-MERGEABLE Fix SVG rendering issues [bug,invalid,needs rebase,CI failing,WMS]  
(17:39) &lt;log-bot&gt;deegree3#1207  dstenger wants to merge 56 commits (196 files) from lat-lon:bugfix/dee-364-svg-rendering-289-7692  
(17:39) &lt;log-bot&gt;deegree3#1207  build error at 2022-09-07 18:18 see https://buildserver.deegree.org/job/pull-request/job/PR-1207/77/display/redirect  
(17:42) &lt;StephanR&gt;I will check if this was one of the PRs which were replaced with rebuild ones (for the next meeting)  
(17:42) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1546  
(17:42) &lt;log-bot&gt;deegree3#1546 Fixed log statement in ApiKey [enhancement]  
(17:42) &lt;log-bot&gt;deegree3#1546  lgoltz wants to merge 1 commits (1 files) from lat-lon:fixLoggingApiKey  
(17:42) &lt;log-bot&gt;deegree3#1546  build success at 2023-07-18 15:29 see https://buildserver.deegree.org/job/pull-request/job/PR-1546/1/display/redirect  
(17:43) &lt;tfr&gt;+1  
(17:43) &lt;StephanR&gt;+1  
(17:43) &lt;stenger&gt;+1  
(17:43) &lt;StephanR&gt;merged  
(17:44) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1555  
(17:44) &lt;log-bot&gt;deegree3#1555 GetFeature request with BBOX filter returns error in blob mode [bug]  
(17:44) &lt;log-bot&gt;deegree3#1555  dstenger wants to merge 1 commits (1 files) from lat-lon:fixUndefinedSrid-XPLANBOX-2220  
(17:44) &lt;log-bot&gt;deegree3#1555  build success at 2023-08-04 11:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1555/1/display/redirect  
(17:46) &lt;tfr&gt;+1  
(17:46) &lt;stenger&gt;+1  
(17:46) &lt;StephanR&gt;+1  
(17:46) &lt;StephanR&gt;merged  
(17:49) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1489  
(17:49) &lt;log-bot&gt;deegree3#1489 NOT-MERGEABLE Improved tests for GMLGeometryValidator handling left- and right-handed CRS [enhancement,CI and build]  
(17:49) &lt;log-bot&gt;deegree3#1489  manuelaromero-guadaltel wants to merge 11 commits (126 files) from guadaltel:issue-1480  
(17:49) &lt;log-bot&gt;deegree3#1489  build success at 2023-07-27 23:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1489/9/display/redirect  
(17:49) &lt;tfr&gt;changed branch from main-3.4 to main  
(17:51) &lt;StephanR&gt;i would try to rebase thar pr and create a pr for main  
(17:51) &lt;tfr&gt;Ok, thanks  
(17:51) &lt;tfr&gt;I will continue with   
(17:51) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1554  
(17:51) &lt;log-bot&gt;deegree3#1554 NOT-MERGEABLE Upgrade spring-javaformat-maven-plugin to 0.0.39 [enhancement,CI and build]  
(17:51) &lt;log-bot&gt;deegree3#1554  lgoltz wants to merge 1 commits (1 files) from lat-lon:upgrade-spring-javaformat-maven-plugin  
(17:51) &lt;log-bot&gt;deegree3#1554  build success at 2023-07-31 07:29 see https://buildserver.deegree.org/job/pull-request/job/PR-1554/1/display/redirect  
(17:52) &lt;stenger&gt;+1  
(17:52) &lt;StephanR&gt;+1  
(17:53) &lt;tfr&gt;+1  
(17:53) &lt;StephanR&gt;merged  
(17:54) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1553  
(17:54) &lt;log-bot&gt;deegree3#1553 Rename CONTRIB.md to CONTRIBUTING.md [TMC discussion,website,easy]  
(17:54) &lt;log-bot&gt;deegree3#1553  julianzz98 wants to merge 1 commits (1 files) from julianzz98:main  
(17:54) &lt;log-bot&gt;deegree3#1553  build success at 2023-07-26 23:49 see https://buildserver.deegree.org/job/pull-request/job/PR-1553/2/display/redirect  
(17:54) &lt;stenger&gt;+1  
(17:54) &lt;tfr&gt;+1  
(17:54) &lt;StephanR&gt;+1  
(17:55) &lt;StephanR&gt;merged  
(17:55) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1533  
(17:55) &lt;log-bot&gt;deegree3#1533 NOT-MERGEABLE Upgrading maven plugins to latest versions [enhancement,CI and build]  
(17:55) &lt;log-bot&gt;deegree3#1533  tfr42 wants to merge 1 commits (3 files) from lat-lon:upgradeMvnSitePlugins-3.5  
(17:55) &lt;log-bot&gt;deegree3#1533  build success at 2023-07-12 19:52 see https://buildserver.deegree.org/job/pull-request/job/PR-1533/3/display/redirect  
(17:57) &lt;stenger&gt;+1  
(17:57) &lt;StephanR&gt;+1  
(17:57) &lt;tfr&gt;+1  
(17:58) &lt;StephanR&gt;merged  
(17:58) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1438  
(17:59) &lt;log-bot&gt;deegree3#1438 Use official jgridshift version with patch [dependencies]  
(17:59) &lt;log-bot&gt;deegree3#1438  dstenger wants to merge 5 commits (3 files) from lat-lon:officialJgridshift-8613-1233  
(17:59) &lt;log-bot&gt;deegree3#1438  build success at 2023-07-28 15:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1438/30/display/redirect  
(17:59) &lt;tfr&gt;+1  
(18:00) &lt;stenger&gt;+1  
(18:00) &lt;StephanR&gt;+1  
(18:01) &lt;StephanR&gt;merged  
(18:02) &lt;tfr&gt;can we switch back to deegree OGCAPI PR?  
(18:02) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/105  
(18:02) &lt;log-bot&gt;deegree-ogcapi#105 Upgraded Maven plugins to latest version [enhancement,build]  
(18:02) &lt;log-bot&gt;deegree-ogcapi#105  tfr42 wants to merge 1 commits (3 files) from lat-lon:upgradeMavenPlugins  
(18:02) &lt;log-bot&gt;deegree-ogcapi#105  build success at 2023-08-09 15:41 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-105/2/display/redirect  
(18:03) &lt;StephanR&gt;+1  
(18:03) &lt;stenger&gt;+1  
(18:03) &lt;tfr&gt;+1  
(18:04) &lt;StephanR&gt;merged  
(18:04) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/106  
(18:04) &lt;log-bot&gt;deegree-ogcapi#106 Removed Maven profile for JDK 1.8 and set JDK 11 as default [enhancement,build]  
(18:04) &lt;log-bot&gt;deegree-ogcapi#106  tfr42 wants to merge 1 commits (1 files) from lat-lon:setJava11ToDefault  
(18:04) &lt;log-bot&gt;deegree-ogcapi#106  build success at 2023-08-09 15:41 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-106/2/display/redirect  
(18:05) &lt;stenger&gt;+1  
(18:05) &lt;tfr&gt;+1  
(18:05) &lt;StephanR&gt;+1  
(18:05) &lt;StephanR&gt;merged  
(18:09) &lt;tfr&gt;Shall we prepare a bugfix release 3.5.1 including the PR merged  
(18:12) &lt;tfr&gt;+1  
(18:17) &lt;stenger&gt;+1  
(18:17) &lt;StephanR&gt;+1 (as we made fixed which may be interesting for users)  
(18:17) &lt;tfr&gt;OK, i will prepare the release 3.5.1  
(18:17) &lt;tfr&gt;Next TMC meeting  
(18:17) &lt;StephanR&gt;Note: this is the rebeased pr from before: https://github.com/deegree/deegree3/pull/1556  
(18:17) &lt;log-bot&gt;deegree3#1556 Improved tests for GMLGeometryValidator handling left- and right-handed CRS (rebase of #1489) [enhancement]  
(18:17) &lt;log-bot&gt;deegree3#1556  stephanr wants to merge 2 commits (9 files) from gritGmbH:enhancement/improve-gmlgeometryvalidator  
(18:20) &lt;tfr&gt;Wednesday 2023-08-23 17h00-18h00 CEST  
(18:20) &lt;StephanR&gt;+1  
(18:20) &lt;tfr&gt;+1  
(18:20) &lt;stenger&gt;+1  
(18:24) &lt;tfr&gt;Thank you and talk to you soon  
(18:24) &lt;tfr&gt;bye  
(18:24) &lt;StephanR&gt;bye  

