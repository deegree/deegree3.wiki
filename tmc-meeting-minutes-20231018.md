# Meeting Minutes 2023-10-18

(16:54) - You are now in #deegree  
(16:54) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at https://www.deegree.org and our wiki at https://github.com/deegree/deegree3/wiki with lots of extra info. Check out a running system at https://www.deegree.org/demo/ and follow us on twitter @deegree_org.  
(16:54) - Topic was set by StephanR in 03.12.2022 at 11:54:41  
(16:54) - https://www.deegree.org (#deegree)  
(16:58) - tfr42 quit (Quit: tfr42)  
(16:58) - tfr42 joined  
(17:00) &lt;StephanR&gt;Hi  
(17:00) - tfr joined  
(17:00) &lt;tfr&gt;Hi  
(17:00) - julian_zz joined  
(17:00) &lt;StephanR&gt;Hi  
(17:01) - stenger joined  
(17:01) &lt;stenger&gt;Hi  
(17:01) &lt;stenger&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/ztp-umkc-hmy  
(17:05) &lt;tfr&gt;What is on our agenda for today?  
(17:07) &lt;tfr&gt;Any open task from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20231004  
(17:07) - copierrj joined  
(17:07) &lt;copierrj&gt;hi  
(17:07) &lt;StephanR&gt;Hi  
(17:07) &lt;StephanR&gt;https://meet.google.com/ztp-umkc-hmy  
(17:13) &lt;StephanR&gt;- Dependabot on H2 upgrade deegree3#1583 or deegree3#1585  
(17:16) &lt;tfr&gt;First topic is the update of the OGC API - Features product overview  
(17:17) &lt;stenger&gt;I am preparing a pull request which is adding deegree to following site: https://github.com/opengeospatial/ogcapi-features/blob/master/implementations/README.adoc  
(17:17) &lt;stenger&gt;Code sprint  
(17:18) &lt;tfr&gt;Open Issues and Open Pull requests  
(17:19) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1562  
(17:19) &lt;log-bot&gt;deegree3#1562 workaround for transformation from epsg:3857 with wrong results   
(17:19) &lt;log-bot&gt;deegree3#1562  stempler wants to merge 1 commits (2 files) from stempler:gauss-test  
(17:19) &lt;log-bot&gt;deegree3#1562  build error at 2023-10-05 11:29 see https://buildserver.deegree.org/job/pull-request/job/PR-1562/7/display/redirect  
(17:19) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/issues/71  
(17:19) &lt;log-bot&gt;deegree-ogcapi#71 Build and release deegree OGC API v1.3 [build,inProgress]  
(17:19) &lt;log-bot&gt;deegree-ogcapi#71  tfr42 opened this issue on 2023-01-02 19:00 * updated 2023-10-10 18:55 * 0 comments  
(17:20) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1580  
(17:20) &lt;log-bot&gt;deegree3#1580 Optimize current Build workflow to Fail-at-end [CI and build]  
(17:20) &lt;log-bot&gt;deegree3#1580  stephanr opened this issue on 2023-10-04 15:25 * updated 2023-10-18 14:31 * 1 comments  
(17:23) &lt;tfr&gt;Let's start with the code sprint  
(17:24) &lt;tfr&gt;Prefered Wed-Fri is the most convenient  
(17:25) &lt;tfr&gt;Shall we meet from Wed-Fri?  
(17:25) &lt;StephanR&gt;+1  
(17:25) &lt;tfr&gt;+1  
(17:25) &lt;stenger&gt;+1  
(17:25) &lt;copierrj&gt;+1  
(17:25) &lt;julian_zz&gt;+1  
(17:26) &lt;copierrj&gt;https://nuudel.digitalcourage.de/qNqJQW6eTFMTzohK  
(17:27) &lt;tfr&gt;Starts then on Wednesday 29th   
(17:27) &lt;tfr&gt;until the 1st of December.  
(17:27) &lt;tfr&gt;right?  
(17:27) &lt;stenger&gt;+1  
(17:27) &lt;StephanR&gt;+1  
(17:30) &lt;tfr&gt;The venue will be again the UPH in Essen  
(17:30) &lt;tfr&gt;like the last meeting  
(17:30) &lt;copierrj&gt;+1  
(17:31) &lt;stenger&gt;+1  
(17:31) &lt;julian_zz&gt;+1  
(17:32) &lt;tfr&gt;I will contact the UPH in Essen if the room is still available  
(17:32) &lt;StephanR&gt;Thanks for that  
(17:34) &lt;tfr&gt;I will also ask OSGeo treasurer for the availble budget  
(17:34) &lt;tfr&gt;Ok, then netxt topic  
(17:34) &lt;tfr&gt;Issues  
(17:34) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1585  
(17:34) &lt;log-bot&gt;deegree3#1585 Bump h2 from 2.1.210 to 2.2.220 and use memory baked instance while testing  [dependencies]  
(17:34) &lt;log-bot&gt;deegree3#1585  stephanr wants to merge 2 commits (2 files) from gritGmbH:enhancement/upgrade-h2-simple  
(17:34) &lt;log-bot&gt;deegree3#1585  build success at 2023-10-18 10:48 see https://buildserver.deegree.org/job/pull-request/job/PR-1583/1/display/redirect  
(17:34) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1583  
(17:34) &lt;log-bot&gt;deegree3#1583 Bump h2 from 2.1.210 to 2.2.220 and use memory baked instance with dummy functions and table while testing [dependencies]  
(17:34) &lt;log-bot&gt;deegree3#1583  stephanr wants to merge 3 commits (2 files) from gritGmbH:enhancement/upgrade-h2  
(17:34) &lt;log-bot&gt;deegree3#1583  build success at 2023-10-18 13:53 see https://buildserver.deegree.org/job/pull-request/job/PR-1583/2/display/redirect  
(17:49) &lt;tfr&gt;Let's vote on PR #1585  
(17:49) &lt;stenger&gt;+1  
(17:49) &lt;copierrj&gt;+1  
(17:49) - julian_zz quit (Quit: Client closed)  
(17:49) - julian_zz joined  
(17:49) &lt;StephanR&gt;+1  
(17:49) &lt;julian_zz&gt;+1  
(17:49) &lt;tfr&gt;+1  
(17:51) &lt;StephanR&gt;Search for netty https://github.com/search?q=repo%3Adeegree%2Fdeegree3%20netty&type=code  
(17:53) &lt;tfr&gt;let's remove the netty dependency from the root pom  
(17:55) &lt;StephanR&gt;fine for me  
(17:55) &lt;stenger&gt;+1  
(17:55) &lt;tfr&gt;+1  
(17:55) &lt;StephanR&gt;+1  
(17:55) &lt;julian_zz&gt;+1  
(17:56) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1584  
(17:56) &lt;log-bot&gt;deegree3#1584 Optimize current Build workflow to only Fail-at-end for tests  
(17:56) &lt;log-bot&gt;deegree3#1584  stephanr wants to merge 1 commits (1 files) from deegree:enhancement/jenkinsfile-run-tests-with-fail-at-end  
(17:56) &lt;log-bot&gt;deegree3#1584  build success at 2023-10-18 14:12 see https://buildserver.deegree.org/job/pull-request/job/PR-1584/2/display/redirect  
(17:56) &lt;copierrj&gt;fyi: https://github.com/deegree/deegree3/pull/1586  
(17:56) &lt;log-bot&gt;deegree3#1586 Remove netty dependency [dependencies]  
(17:56) &lt;log-bot&gt;deegree3#1586  copierrj wants to merge 1 commits (1 files) from deegree:remove_netty  
(17:59) &lt;StephanR&gt;FYI #1585 finished succesful  
(18:02) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1585 approved  
(18:02) &lt;log-bot&gt;deegree3#1585 CLOSED NOT-MERGEABLE Bump h2 from 2.1.210 to 2.2.220 and use memory baked instance while testing  [dependencies]  
(18:02) &lt;log-bot&gt;deegree3#1585  stephanr wants to merge 2 commits (2 files) from gritGmbH:enhancement/upgrade-h2-simple  
(18:02) &lt;log-bot&gt;deegree3#1585  build success at 2023-10-18 15:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1585/1/display/redirect  
(18:02) &lt;copierrj&gt;and merged  
(18:02) &lt;tfr&gt;Votes for https://github.com/deegree/deegree3/pull/1584 please  
(18:02) &lt;tfr&gt;0  
(18:03) &lt;stenger&gt;0  
(18:03) &lt;copierrj&gt;+1  
(18:04) &lt;StephanR&gt;+1 (at the moment, but open to improve)  
(18:05) &lt;julian_zz&gt;+1  
(18:06) - julian_zz quit (Quit: Client closed)  
(18:07) - julian_zz joined  
(18:07) &lt;tfr&gt;appproved  
(18:07) &lt;copierrj&gt;merged  
(18:08) - stenger quit (Quit: Client closed)  
(18:08) &lt;julian_zz&gt;Have to go, see you in two weeks!  
(18:08) - stenger joined  
(18:09) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1562  
(18:09) &lt;log-bot&gt;deegree3#1562 workaround for transformation from epsg:3857 with wrong results   
(18:09) &lt;log-bot&gt;deegree3#1562  stempler wants to merge 1 commits (2 files) from stempler:gauss-test  
(18:09) &lt;log-bot&gt;deegree3#1562  build pending at 2023-10-18 16:08 see https://buildserver.deegree.org/job/pull-request/job/PR-1562/display/redirect  
(18:16) &lt;tfr&gt;The build is still running  
(18:18) &lt;tfr&gt;I do propose to postpone the decision to next meeting  
(18:19) - julian_zz quit (Quit: Client closed)  
(18:21) &lt;stenger&gt;+1  
(18:21) &lt;stenger&gt;fyi: https://github.com/opengeospatial/ogcapi-features/pull/863  
(18:21) &lt;log-bot&gt;ogcapi-features#863 Add deegree to list of server implementations  
(18:21) &lt;log-bot&gt;ogcapi-features#863  dstenger wants to merge 1 commits (3 files) from lat-lon:addDeegreeServerImplementation  
(18:22) &lt;StephanR&gt;+1  
(18:23) &lt;copierrj&gt;next meeting: 2nd of november  
(18:24) &lt;tfr&gt;+1  
(18:24) &lt;StephanR&gt;+1  
(18:24) &lt;copierrj&gt;17:00h-1800h  
(18:24) &lt;stenger&gt;+1  
(18:24) &lt;tfr&gt;+1  
(18:24) &lt;StephanR&gt;+1  
(18:24) &lt;copierrj&gt;+1  
(18:24) - stenger quit (Quit: Client closed)  
(18:25) &lt;copierrj&gt;bye  
(18:25) - copierrj quit (Quit: Client closed)  
(18:25) &lt;StephanR&gt;bye  
(18:26) - stenger joined  
(18:26) &lt;stenger&gt;Bye  
(18:26) - stenger quit (Client Quit)  
