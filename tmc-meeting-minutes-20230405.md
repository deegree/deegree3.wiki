# TMC Meeting Minutes 2023-04-05

(16:59) &lt;stempler&gt;Hi  
(16:59) &lt;StephanR&gt;Hi  
(16:59) &lt;stenger&gt;Hi  
(17:00) &lt;StephanR&gt;Hi  
(17:00) &lt;StephanR&gt;https://meet.google.com/ehw-qiqh-tbb  
(17:01) - tfr joined  
(17:02) &lt;tfr&gt;Hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/ehw-qiqh-tbb  
(17:02) &lt;tfr&gt;Hello  
(17:04) - copierrj joined  
(17:04) &lt;copierrj&gt;hi  
(17:04) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/ehw-qiqh-tbb  
(17:04) &lt;tfr&gt;Hi  
(17:04) &lt;StephanR&gt;I restart my browser mom  
(17:05) &lt;tfr&gt;Welcome everybody  
(17:05) &lt;tfr&gt;Chatlog from last TMC meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230322  
(17:06) &lt;stenger&gt;deegree Issues  
(17:06) &lt;stenger&gt;deegree Pull Requests  
(17:06) &lt;stempler&gt;I would be happy if we could discuss some of the open deegree-ogcapi Pull Requests  
(17:07) &lt;tfr&gt;No open action from last meeting  
(17:07) &lt;tfr&gt;Any other topics for todays meeting?  
(17:08) &lt;tfr&gt;The infrastructure topics will be discussed at the end of the meeting  
(17:09) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/64  
(17:09) &lt;copierrj&gt;+1  
(17:09) &lt;StephanR&gt;+1  
(17:09) &lt;tfr&gt;+1  
(17:09) &lt;copierrj&gt;https://github.com/deegree/infrastructure/pull/63  
(17:09) &lt;tfr&gt;+1  
(17:09) &lt;StephanR&gt;+1  
(17:09) &lt;copierrj&gt;+1  
(17:10) &lt;copierrj&gt;64 is merged  
(17:10) &lt;stenger&gt;+1  
(17:10) &lt;copierrj&gt;63 has merge conflict  
(17:10) &lt;copierrj&gt;postponed to later  
(17:11) &lt;tfr&gt;Ok, then let's start with the PR for deegree OGC API  
(17:12) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pulls  
(17:12) &lt;stempler&gt;https://github.com/deegree/deegree-ogcapi/pull/81  
(17:12) &lt;log-bot&gt;deegree-ogcapi#81 feat: support overriding accepted format [enhancement]  
(17:12) &lt;log-bot&gt;deegree-ogcapi#81  stempler wants to merge 2 commits (11 files) from wetransform-os:pr/override-accept  
(17:12) &lt;log-bot&gt;deegree-ogcapi#81  build success at 2023-03-31 08:51 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-81/3/display/redirect  
(17:14) &lt;stempler&gt;Related ticket is https://github.com/deegree/deegree-ogcapi/issues/76  
(17:14) &lt;log-bot&gt;deegree-ogcapi#76 Add OAS 3 URL with file extension [feature,contributions welcome]  
(17:14) &lt;log-bot&gt;deegree-ogcapi#76  Kate-Lyndegaard opened this issue on 2023-02-22 14:42 * updated 2023-03-31 08:50 * 5 comments  
(17:15) - stempler quit (Quit: Client closed)  
(17:19) &lt;copierrj&gt;let's vote on: https://github.com/deegree/deegree-ogcapi/pull/81  
(17:19) &lt;tfr&gt;related to the license header we have issue https://github.com/deegree/deegree3/issues/1434  
(17:19) &lt;log-bot&gt;deegree3#1434 Update license header and statement of authors in source files [TMC discussion]  
(17:20) &lt;log-bot&gt;deegree3#1434  tfr42 opened this issue on 2022-12-06 17:00 * updated 2022-12-06 17:05 * 0 comments  
(17:20) &lt;copierrj&gt;+1  
(17:21) &lt;StephanR&gt;+1  
(17:22) &lt;stenger&gt;+1  
(17:22) &lt;julianzz[m]&gt;+1  
(17:23) &lt;tfr&gt;+1  
(17:23) &lt;copierrj&gt;merged  
(17:23) - stempler joined  
(17:23) &lt;stempler&gt;https://github.com/deegree/deegree-ogcapi/pull/90  
(17:23) &lt;log-bot&gt;deegree-ogcapi#90 NOT-MERGEABLE fix: use storage CRS code from list of supported CRS [enhancement]  
(17:23) &lt;log-bot&gt;deegree-ogcapi#90  stempler wants to merge 1 commits (4 files) from wetransform-os:pr/storage-crs-code  
(17:23) &lt;log-bot&gt;deegree-ogcapi#90  build success at 2023-03-31 08:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-90/1/display/redirect  
(17:32) &lt;stempler&gt;Example service: https://test.haleconnect.de/ogcapi/datasets/simplified-addresses  
(17:35) &lt;tfr&gt;Here is the reminder issue that we want to talk about code formatting https://github.com/deegree/deegree3/issues/1260  
(17:35) &lt;log-bot&gt;deegree3#1260 Reevaluate the code style used for deegree [TMC discussion]  
(17:35) &lt;log-bot&gt;deegree3#1260  tfr42 opened this issue on 2022-01-05 17:57 * updated 2022-01-30 14:02 * 1 comments  
(17:35) &lt;copierrj&gt;let's vote on https://github.com/deegree/deegree-ogcapi/pull/90  
(17:35) &lt;copierrj&gt;+1  
(17:35) &lt;stenger&gt;+1  
(17:35) &lt;StephanR&gt;+1  
(17:35) &lt;julianzz[m]&gt;+1  
(17:36) &lt;tfr&gt;+1  
(17:36) &lt;copierrj&gt;merged  
(17:38) &lt;stempler&gt;https://github.com/deegree/deegree-ogcapi/pull/86  
(17:38) &lt;log-bot&gt;deegree-ogcapi#86 build: add Dockerfile for building Docker image [feature,build]  
(17:38) &lt;log-bot&gt;deegree-ogcapi#86  stempler wants to merge 1 commits (3 files) from wetransform-os:pr-dockerfile  
(17:38) &lt;log-bot&gt;deegree-ogcapi#86  build success at 2023-03-30 18:41 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-86/2/display/redirect  
(17:52) &lt;stenger&gt;+1  
(17:54) &lt;StephanR&gt;+1  
(17:54) &lt;julianzz[m]&gt;+1  
(17:54) &lt;copierrj&gt;+1  
(17:54) &lt;tfr&gt;+1  
(17:55) &lt;copierrj&gt;merged  
(17:57) &lt;tfr&gt;Moving to deegree webservices  
(17:57) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1482  
(17:57) &lt;log-bot&gt;deegree3#1482 Upgrade of Spring dependencies [CVE,dependencies]  
(17:57) &lt;log-bot&gt;deegree3#1482  tfr42 wants to merge 1 commits (2 files) from lat-lon:upgradeSpringDependenciesCVE  
(17:57) &lt;log-bot&gt;deegree3#1482  build success at 2023-04-05 14:01 see https://buildserver.deegree.org/job/pull-request/job/PR-1482/1/display/redirect  
(17:58) &lt;copierrj&gt;+1  
(17:58) &lt;stenger&gt;+1  
(17:58) &lt;tfr&gt;+1  
(17:58) &lt;StephanR&gt;+1  
(17:59) &lt;copierrj&gt;merged  
(17:59) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1483  
(17:59) &lt;log-bot&gt;deegree3#1483 Upgrade of woodstox to v5.1.0 [CVE,dependencies]  
(17:59) &lt;log-bot&gt;deegree3#1483  tfr42 wants to merge 1 commits (2 files) from lat-lon:upgradeWoodstox  
(17:59) &lt;log-bot&gt;deegree3#1483  build success at 2023-04-05 14:01 see https://buildserver.deegree.org/job/pull-request/job/PR-1483/1/display/redirect  
(18:00) &lt;copierrj&gt;+1  
(18:00) &lt;stenger&gt;+1  
(18:00) &lt;tfr&gt;+1  
(18:00) &lt;StephanR&gt;+1  
(18:00) &lt;copierrj&gt;merged  
(18:00) &lt;julianzz[m]&gt;+1  
(18:01) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/1481  
(18:01) &lt;log-bot&gt;deegree3#1481 WFS sets namespace prefix in title of a FeatureType  
(18:01) &lt;log-bot&gt;deegree3#1481  dstenger opened this issue on 2023-04-04 09:25 * updated 2023-04-04 09:25 * 0 comments  
(18:02) - stempler quit (Quit: Ping timeout (120 seconds))  
(18:03) - stempler joined  
(18:08) &lt;tfr&gt;The codesprint is planned from 2023-05-11 until 2023-05-13. Unfortunately neither at the LinuxHotel nor at the UnperfektHaus in Essen there are rooms available for 5+ persons. So if we stay with the date everybody must organise accommodation for him/herself.  
(18:10) &lt;tfr&gt;https://www.openstreetmap.org/search?query=unperfekthaus#map=19/51.45885/7.00735  
(18:11) &lt;stempler&gt;I'm afraid my internet connection is really bad right now. I say goodbye already. Thanks a lot everyone!  
(18:12) &lt;julianzz[m]&gt;Goodbye, thanks for the participation!  
(18:12) &lt;copierrj&gt;bye, thx  
(18:14) &lt;tfr&gt;Thanks  
(18:22) &lt;tfr&gt;Next meeting?  
(18:22) &lt;tfr&gt;2023-04-19 at 1700-1800 CEST  
(18:22) &lt;copierrj&gt;+1  
(18:22) &lt;tfr&gt;+1  
(18:22) &lt;stenger&gt;+1  
(18:22) &lt;StephanR&gt;+1  
(18:23) &lt;copierrj&gt;bye  
(18:23) &lt;tfr&gt;bye  
(18:23) &lt;julianzz[m]&gt;+1  
(18:23) &lt;julianzz[m]&gt;bye  
