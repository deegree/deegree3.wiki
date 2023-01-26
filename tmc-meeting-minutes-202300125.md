# TMC Meeting Minutes 2023-01-25

(16:59) &lt;stenger&gt;Hi  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;tfr42[m]&gt;Hi   
(17:01) &lt;tfr42[m]&gt;https://meet.google.com/tmf-eaho-oah  
(17:02) - copierrj joined  
(17:02) &lt;copierrj&gt;hi  
(17:02) &lt;tfr42&gt;Hi  
(17:02) &lt;tfr42&gt;https://meet.google.com/tmf-eaho-oah  
(17:02) &lt;StephanR&gt;Hi  
(17:03) &lt;tfr42&gt;Chat log from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230112  
(17:05) &lt;tfr42&gt;Issue regarding the proposal for lightweight WAR files: https://github.com/deegree/deegree3/issues/1450  
(17:05) &lt;log-bot&gt;deegree3#1450 Modular and lightweight deegree web services web app [documentation,CI and build,modules]  
(17:05) &lt;log-bot&gt;deegree3#1450  tfr42 opened this issue on 2023-01-12 10:50 * updated 2023-01-12 10:50 * 0 comments  
(17:06) &lt;tfr42&gt;other topics for today  
(17:06) &lt;tfr42&gt;PR for infrastructure  
(17:06) &lt;tfr42&gt;JAXB 3 and JDK 17 support  
(17:06) &lt;StephanR&gt;Short Info on https://github.com/deegree/deegree3/issues/1451  
(17:06) &lt;log-bot&gt;deegree3#1451 Serialization of ExecutionContext in GML loader slows down large load operations [bug,tools]  
(17:06) &lt;log-bot&gt;deegree3#1451  stephanr opened this issue on 2023-01-13 09:54 * updated 2023-01-13 09:54 * 0 comments  
(17:07) &lt;stenger&gt;PRs of report https://github.com/deegree/deegree3/milestone/29  
(17:08) &lt;tfr42&gt;and of course finally merging open PR for 3.5 milestone  
(17:08) &lt;tfr42&gt;Let's start with an update on https://github.com/deegree/deegree3/issues/1451  
(17:23) &lt;tfr42&gt;Related PR https://github.com/deegree/deegree3/pull/1454  
(17:24) &lt;log-bot&gt;deegree3#1454 Add option to skip reference check in GmlLoader tool [enhancement,tools]  
(17:24) &lt;log-bot&gt;deegree3#1454  stephanr wants to merge 2 commits (4 files) from gritGmbH:enhancement/gml-tool-skip-reference-check  
(17:24) &lt;log-bot&gt;deegree3#1454  build success at 2023-01-19 18:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1454/1/display/redirect  
(17:25) &lt;tfr42&gt;The related PR is https://github.com/deegree/deegree3/pull/1454  
(17:25) &lt;copierrj&gt;+1  
(17:25) &lt;StephanR&gt;+1  
(17:25) &lt;tfr42&gt;+1  
(17:26) &lt;stenger&gt;+1  
(17:26) &lt;copierrj&gt;merged  
(17:26) &lt;tfr42&gt;Short discussion about Issue regarding the proposal for lightweight WAR files: https://github.com/deegree/deegree3/issues/1450  
(17:26) &lt;log-bot&gt;deegree3#1450 Modular and lightweight deegree web services web app [documentation,CI and build,modules]  
(17:26) &lt;log-bot&gt;deegree3#1450  tfr42 opened this issue on 2023-01-12 10:50 * updated 2023-01-12 10:50 * 0 comments  
(17:31) - tfr42 quit (Read error: Connection reset by peer)  
(17:31) - tfr42 joined  
(17:32) &lt;StephanR&gt;Including all redistributable jdbc would be fine for me if they wont increase the size to much  
(17:33) - tfr42 quit (Remote host closed the connection)  
(17:34) - tfr42 joined  
(17:36) - tfr42 quit (Remote host closed the connection)  
(17:36) - tfr42 joined  
(17:38) &lt;tfr42&gt;Ok, thanks for the feedback. I will prepare a PR.  
(17:38) &lt;StephanR&gt;Great  
(17:39) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1436   
(17:39) &lt;log-bot&gt;deegree3#1436 Move maven module with documentation to root level [documentation]  
(17:39) &lt;log-bot&gt;deegree3#1436  tfr42 opened this issue on 2022-12-08 11:44 * updated 2022-12-14 17:00 * 0 comments  
(17:39) &lt;tfr42&gt;shall be done for 3.5 as well  
(17:39) &lt;StephanR&gt;+1 That would also be nice  
(17:40) &lt;tfr42&gt;Then let's move on with PR for the infrastructure  
(17:40) &lt;tfr42&gt;Upgrade of Nexus to latest bugfix https://github.com/deegree/infrastructure/pull/52  
(17:41) &lt;copierrj&gt;+1  
(17:41) &lt;stenger&gt;+1  
(17:41) &lt;StephanR&gt;+1  
(17:41) &lt;tfr42&gt;+1  
(17:41) &lt;copierrj&gt;merged  
(17:42) &lt;copierrj&gt;https://github.com/deegree/deegree3/issues/1451  
(17:42) &lt;log-bot&gt;deegree3#1451 Serialization of ExecutionContext in GML loader slows down large load operations [bug,tools]  
(17:42) &lt;log-bot&gt;deegree3#1451  stephanr opened this issue on 2023-01-13 09:54 * updated 2023-01-13 09:54 * 0 comments  
(17:43) &lt;copierrj&gt;https://github.com/deegree/infrastructure/pull/53  
(17:43) &lt;copierrj&gt;+1  
(17:43) &lt;stenger&gt;+1  
(17:43) &lt;StephanR&gt;+1  
(17:43) &lt;tfr42&gt;+1  
(17:44) &lt;copierrj&gt;merged  
(17:45) &lt;tfr42&gt;Ok, then continue with the PR related to JAXB  
(17:47) - tfr42 quit (Remote host closed the connection)  
(17:47) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1460  
(17:47) &lt;log-bot&gt;deegree3#1460 Upgrade of JAXB implementation to v2.3.7 [dependencies]  
(17:47) &lt;log-bot&gt;deegree3#1460  tfr42 wants to merge 1 commits (2 files) from lat-lon:upgradeJaxbDependencies  
(17:47) &lt;log-bot&gt;deegree3#1460  build success at 2023-01-24 05:45 see https://buildserver.deegree.org/job/pull-request/job/PR-1460/2/display/redirect  
(17:47) - tfr42 joined  
(17:50) - tfr42 quit (Remote host closed the connection)  
(17:51) - tfr42 joined  
(17:53) - tfr joined  
(17:57) - tfr42 quit (Remote host closed the connection)  
(17:58) &lt;StephanR&gt;+1  
(17:58) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1460  
(17:58) &lt;stenger&gt;+1  
(17:58) &lt;copierrj&gt;+1  
(17:58) - tfr42 joined  
(17:59) &lt;tfr42&gt;+1  
(17:59) &lt;copierrj&gt;merged  
(17:59) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1459  
(17:59) &lt;log-bot&gt;deegree3#1459 NOT-MERGEABLE Fix for dependency conflicts introduced with ehcache 3.x upgrade (PR #1441) [dependencies,CI and build]  
(17:59) &lt;log-bot&gt;deegree3#1459  tfr42 wants to merge 1 commits (1 files) from lat-lon:fixJaxbDependencies  
(17:59) &lt;log-bot&gt;deegree3#1459  build success at 2023-01-23 18:42 see https://buildserver.deegree.org/job/pull-request/job/PR-1459/1/display/redirect  
(17:59) - tfr42 quit (Read error: Connection reset by peer)  
(17:59) - tfr42 joined  
(18:00) &lt;tfr&gt;+1  
(18:00) &lt;copierrj&gt;+1  
(18:00) &lt;stenger&gt;+1  
(18:00) &lt;StephanR&gt;+1  
(18:00) &lt;copierrj&gt;merged  
(18:00) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1462  
(18:00) &lt;log-bot&gt;deegree3#1462 Upgrade of json-path to 2.7.0 [dependencies]  
(18:00) &lt;log-bot&gt;deegree3#1462  lgoltz wants to merge 1 commits (1 files) from lat-lon:upgradeJsonPathDependencies  
(18:00) &lt;log-bot&gt;deegree3#1462  build success at 2023-01-24 10:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1462/1/display/redirect  
(18:01) &lt;copierrj&gt;+1  
(18:01) &lt;stenger&gt;+1  
(18:01) &lt;tfr&gt;+1  
(18:01) &lt;StephanR&gt;+1  
(18:01) &lt;copierrj&gt;merged  
(18:02) &lt;StephanR&gt;https://meet.google.com/usm-tnhh-fey  
(18:18) - tfr42 quit (Read error: Connection reset by peer)  
(18:19) &lt;StephanR&gt;com.sun.xml.ws  
(18:19) - tfr42 joined  
(18:19) &lt;StephanR&gt;javax.ws  
(18:22) - tfr42 quit (Remote host closed the connection)  
(18:22) - tfr42 joined  
(18:26) - tfr quit (Ping timeout: 255 seconds)  
(18:26) - tfr joined  
(18:28) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1452  
(18:28) &lt;log-bot&gt;deegree3#1452 Enforce UTF-8 as platform encoding in unit tests  
(18:28) &lt;log-bot&gt;deegree3#1452  KevinvdBosch wants to merge 1 commits (1 files) from IDgis:add_surefire_encoding  
(18:28) &lt;log-bot&gt;deegree3#1452  build success at 2023-01-13 16:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1452/1/display/redirect  
(18:33) &lt;tfr42&gt;Next meeting?  
(18:34) &lt;tfr&gt;+1  
(18:34) &lt;copierrj&gt;8th of Februari  
(18:34) &lt;copierrj&gt;+1  
(18:34) &lt;stenger&gt;+1  
(18:34) &lt;copierrj&gt;17:00h - 18:00h  
(18:34) &lt;StephanR&gt;+1  
(18:34) &lt;copierrj&gt;bye  
(18:35) - copierrj quit (Quit: Client closed)  
(18:35) - tfr42 quit (Remote host closed the connection)  
(18:35) &lt;tfr&gt;bye  
(18:35) &lt;stenger&gt;Bye  
(18:35) &lt;StephanR&gt;bye  
