# TMC Meeting Minutes 2022-12-14

(17:03) &lt;tfr42&gt;Hi   
(17:03) &lt;StephanR&gt;Hi  
(17:03) &lt;tfr42&gt;I will join in approx 5 min  
(17:03) &lt;tfr42&gt;sorry  
(17:04) - copierrj joined  
(17:04) &lt;copierrj&gt;hi  
(17:04) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/zgx-dnid-dvn  
(17:06) &lt;stenger&gt;What is on the agenda for today?  
(17:07) &lt;stenger&gt;Issue: https://github.com/deegree/deegree3/issues/1422  
(17:07) &lt;log-bot&gt;deegree3#1422 Temporal filter PropertyIsLessThan is not working [bug]  
(17:07) &lt;log-bot&gt;deegree3#1422  dstenger opened this issue on 2022-11-10 10:05 * updated 2022-11-30 11:14 * 3 comments  
(17:08) &lt;stenger&gt;PRs and issues for deegree 3.5: https://github.com/deegree/deegree3/milestone/29  
(17:11) &lt;stenger&gt;Let' discuss: https://github.com/deegree/deegree3/issues/1422  
(17:12) &lt;stenger&gt;https://github.com/opengeospatial/ets-wfs20/issues/224#issuecomment-1311672294  
(17:13) &lt;log-bot&gt;ets-wfs20#224 "property is less than" tests are failing for valid data  
(17:13) &lt;log-bot&gt;ets-wfs20#224  JohannaOtt opened this issue on 2022-02-18 08:15 * updated 2022-11-24 17:18 * 9 comments  
(17:22) &lt;tfr42[m]&gt;Let's have a short look into the list of open tasks in https://github.com/orgs/deegree/projects/3/views/1  
(17:23) &lt;stenger&gt;Decision: I will split both reported issues into two separate GitHub issues. Only the one about nil values will be labeled as a bug.  
(17:27) &lt;StephanR&gt;great, thanks  
(17:33) &lt;tfr42[m]&gt;Let's remove org and repo under https://github.com/orgs/FOSSGIS-Hacking-Event/  
(17:33) &lt;copierrj&gt;+1  
(17:33) &lt;tfr42[m]&gt;It hasn't been used for years   
(17:33) &lt;tfr42[m]&gt;+1  
(17:33) &lt;StephanR&gt;+1  
(17:33) &lt;stenger&gt;+1  
(17:36) &lt;tfr42[m]&gt;Proposal is to remove the Github actions worklow file https://github.com/deegree/deegree3/blob/main/.github/workflows/maven.yml  
(17:36) &lt;copierrj&gt;+1  
(17:36) &lt;stenger&gt;+1  
(17:36) &lt;tfr42[m]&gt;+1  
(17:36) &lt;StephanR&gt;+1  
(17:38) &lt;StephanR&gt;httpd://github.com/deegree/deegree3/pull/1421  
(17:38) &lt;tfr42[m]&gt;Shall we move on to PR?  
(17:39) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1421  
(17:39) &lt;log-bot&gt;deegree3#1421 Make last glyph of font reachable for point rendering [bug,WMS]  
(17:39) &lt;log-bot&gt;deegree3#1421  stephanr wants to merge 2 commits (5 files) from gritGmbH:bugfix/last-font-symbol-unreachable  
(17:39) &lt;log-bot&gt;deegree3#1421  build success at 2022-12-14 16:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1421/6/display/redirect  
(17:40) &lt;copierrj&gt;+1  
(17:40) &lt;StephanR&gt;+1  
(17:40) &lt;stenger&gt;+1  
(17:41) &lt;tfr42[m]&gt;+1  
(17:41) &lt;copierrj&gt;merged  
(17:41) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1407  
(17:41) &lt;log-bot&gt;deegree3#1407 Add support for rectangular (box-styled) halo [enhancement,WMS]  
(17:41) &lt;log-bot&gt;deegree3#1407  stephanr wants to merge 5 commits (9 files) from gritGmbH:enhancement/box-styled-halo-83  
(17:41) &lt;log-bot&gt;deegree3#1407  build success at 2022-12-14 16:20 see https://buildserver.deegree.org/job/pull-request/job/PR-1407/13/display/redirect  
(17:43) &lt;stenger&gt;+1  
(17:44) &lt;copierrj&gt;+1  
(17:44) &lt;StephanR&gt;+1  
(17:44) &lt;tfr42[m]&gt;+1  
(17:44) &lt;copierrj&gt;merged  
(17:45) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1417  
(17:45) &lt;log-bot&gt;deegree3#1417 Register True-Type fonts at workspace startup [enhancement,needs discussion,TMC discussion,WMS,workspace]  
(17:45) &lt;log-bot&gt;deegree3#1417  stephanr wants to merge 3 commits (6 files) from gritGmbH:enhancement/add-font-loader  
(17:45) &lt;log-bot&gt;deegree3#1417  build success at 2022-12-07 18:42 see https://buildserver.deegree.org/job/pull-request/job/PR-1417/8/display/redirect  
(17:46) &lt;tfr42[m]&gt;https://github.com/deegree/deegree3/pull/1439  
(17:46) &lt;log-bot&gt;deegree3#1439 bump dbcp2 to 2.9.0 and commons-pool2 to 2.11.1 [enhancement,dependencies]  
(17:46) &lt;log-bot&gt;deegree3#1439  tfr42 wants to merge 1 commits (1 files) from lat-lon:upgradeDBCP  
(17:46) &lt;log-bot&gt;deegree3#1439  build success at 2022-12-14 15:45 see https://buildserver.deegree.org/job/pull-request/job/PR-1439/1/display/redirect  
(17:46) &lt;stenger&gt;+1  
(17:46) &lt;copierrj&gt;+1  
(17:46) &lt;StephanR&gt;+1  
(17:46) &lt;tfr42[m]&gt;+1  
(17:46) &lt;copierrj&gt;erged  
(17:46) &lt;copierrj&gt;merged  
(17:47) &lt;tfr42[m]&gt;https://github.com/deegree/deegree-ogcapi/pull/64  
(17:47) &lt;log-bot&gt;deegree-ogcapi#64 Upgrade jackson from 2.13.4 to 2.14.1 [enhancement,dependencies]  
(17:47) &lt;log-bot&gt;deegree-ogcapi#64  tfr42 wants to merge 1 commits (1 files) from lat-lon:upgradeJackson_2.14.1  
(17:47) &lt;stenger&gt;+1  
(17:47) &lt;tfr42[m]&gt;+1  
(17:47) &lt;StephanR&gt;+1  
(17:47) &lt;copierrj&gt;+1  
(17:48) &lt;copierrj&gt;merged  
(17:50) &lt;tfr42[m]&gt;https://github.com/deegree/deegree3/pull/1435  
(17:50) &lt;log-bot&gt;deegree3#1435 Fix table name in generated create index statement [bug,tools]  
(17:50) &lt;log-bot&gt;deegree3#1435  lgoltz wants to merge 1 commits (1 files) from lat-lon:fixTableInIndex-15  
(17:50) &lt;log-bot&gt;deegree3#1435  build success at 2022-12-07 18:29 see https://buildserver.deegree.org/job/pull-request/job/PR-1435/2/display/redirect  
(17:52) &lt;StephanR&gt;+1 (because it is used multiple times already in the PostGISDDLCreator.java)  
(17:53) &lt;stenger&gt;+1  
(17:53) &lt;copierrj&gt;+1  
(17:53) &lt;tfr42[m]&gt;+1  
(17:54) &lt;copierrj&gt;merged  
(17:54) &lt;tfr42[m]&gt;Do we like to have a backport of it for 3.4 line?  
(17:55) &lt;stenger&gt;0  
(17:55) &lt;StephanR&gt;0  
(17:55) &lt;tfr42[m]&gt;0  
(17:55) &lt;tfr42[m]&gt;Concluded backport is not required  
(17:55) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1391  
(17:55) &lt;log-bot&gt;deegree3#1391 NOT-MERGEABLE Allow disabling trimming of simple property values in GML reader [enhancement]  
(17:55) &lt;log-bot&gt;deegree3#1391  stephanr wants to merge 1 commits (2 files) from gritGmbH:enhancement/gml-reader-whitespace-trim-configurable  
(17:55) &lt;log-bot&gt;deegree3#1391  build success at 2022-12-07 18:51 see https://buildserver.deegree.org/job/pull-request/job/PR-1391/12/display/redirect  
(17:56) &lt;copierrj&gt;+1  
(17:56) &lt;StephanR&gt;+1  
(17:56) &lt;tfr42[m]&gt;+1  
(17:57) &lt;stenger&gt;+1  
(17:57) &lt;copierrj&gt;merged  
(17:57) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1417  
(18:00) - tfr quit (Read error: Connection reset by peer)  
(18:01) - tfr joined  
(18:01) &lt;copierrj&gt;+1  
(18:03) &lt;stenger&gt;0  
(18:07) &lt;tfr42[m]&gt;0 (adding more resources to the file based workspace)  
(18:08) &lt;StephanR&gt;as i have no strong opinion, but in general would say it is useful  
(18:08) &lt;StephanR&gt;so +1  
(18:09) &lt;copierrj&gt;postpone + remove milestone?  
(18:09) &lt;StephanR&gt;+1  
(18:09) &lt;copierrj&gt;+1  
(18:11) &lt;stenger&gt;+1  
(18:11) &lt;tfr42[m]&gt;+1  
(18:11) &lt;copierrj&gt;milestone removed  
(18:13) &lt;tfr42[m]&gt;Let's have a merge session next week same day   
(18:14) &lt;tfr42[m]&gt;Wednesday 1700-1800 CET  
(18:14) &lt;copierrj&gt;+1  
(18:14) &lt;StephanR&gt;+1  
(18:14) &lt;tfr42[m]&gt;+1  
(18:14) &lt;stenger&gt;0  
(18:17) &lt;copierrj&gt;bye  
(18:17) &lt;tfr42[m]&gt;Talk to you next week  
(18:17) &lt;tfr42[m]&gt;bye  
(18:17) &lt;stenger&gt;Bye  
(18:17) &lt;StephanR&gt;bye  
