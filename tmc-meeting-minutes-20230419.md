# TMC Meeting Minutes 2023-04-19

(17:02) &lt;EnriqueSORIANO-i&gt;hello  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;tfr&gt;We are not complete yet. Let's wait a second.  
(17:02) &lt;manuelaromero&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/thu-hach-mji  
(17:05) &lt;tfr&gt;What is on our agenda for today?  
(17:07) &lt;tfr&gt;Nexts weeks OGC/OSGeo/ASF code sprint and our participation  
(17:07) &lt;tfr&gt;deegree community code sprint update  
(17:08) &lt;tfr&gt;infrastructure updates  
(17:08) &lt;julianzz[m]&gt;infrastructure permissions?  
(17:08) - copierrj joined  
(17:08) &lt;copierrj&gt;hi  
(17:08) &lt;StephanR&gt;Log of last tmc meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230405  
(17:08) &lt;StephanR&gt;https://meet.google.com/thu-hach-mji  
(17:09) &lt;stenger&gt;Renewal of Reference Implementations  
(17:09) &lt;tfr&gt;open issues for deegree such as issue #1480  
(17:10) &lt;tfr&gt;PR for deegree OGC API   
(17:10) &lt;tfr&gt;PR for deegree webservices  
(17:13) - log-bot joined  
(17:13) - manuelaromero quit (Quit: Client closed)  
(17:14) - manuelaromero joined  
(17:21) &lt;tfr&gt;Next topic?  
(17:22) &lt;tfr&gt;organisational topics  
(17:22) &lt;tfr&gt;the planned code sprints  
(17:24) &lt;tfr&gt;Room is reserved at the UPH in Essen. The costs of the room are higher than expected. May we need additional funding.  
(17:25) &lt;tfr&gt;I will contact OSGeo and FOSSGIS e.v (German local chapter of OSGeo)  
(17:26) &lt;tfr&gt;Date is confirmed from 2023-05-11 to 2023-05-13 at the UPH in Essen city   
(17:26) &lt;tfr&gt;+Participants are asked to organise accomodation themselfs  
(17:27) &lt;copierrj&gt;+1  
(17:27) &lt;tfr&gt;+1  
(17:27) &lt;StephanR&gt;+1  
(17:27) &lt;stenger&gt;+1  
(17:27) &lt;tfr&gt;Then short info about the ASF/OGC/OSGeo code sprint  
(17:27) &lt;julianzz[m]&gt;+1  
(17:30) &lt;tfr&gt;I will try to participate and present deegree  
(17:30) &lt;copierrj&gt;great!  
(17:31) &lt;tfr&gt;https://github.com/opengeospatial/developer-events/wiki/Open-Standards-and-Open-Source-Software-Code-Sprint  
(17:31) &lt;tfr&gt;for more information about the code sprint  
(17:32) &lt;tfr&gt;Next topic - Renewal of Reference Implementations    
(17:33) &lt;tfr&gt;I do propose to certify deegree webservices 3.5 (SNAPSHOT) and deegree OGC API 1.3 (SNAPSHOT)  
(17:33) &lt;stenger&gt;+1  
(17:33) &lt;copierrj&gt;+1  
(17:33) &lt;StephanR&gt;+1  
(17:33) - manuelaromero quit (Quit: Client closed)  
(17:34) - EnriqueSORIANO-i quit (Quit: Client closed)  
(17:34) &lt;julianzz[m]&gt;+1  
(17:38) &lt;tfr&gt;I do propose to add a new wiki page in https://github.com/deegree/deegree3/wiki  
(17:39) &lt;copierrj&gt;+1  
(17:39) &lt;stenger&gt;+1  
(17:39) &lt;StephanR&gt;+1  
(17:39) &lt;tfr&gt;+1  
(17:39) &lt;julianzz[m]&gt;+1  
(17:41) &lt;tfr&gt;Short look into issue https://github.com/deegree/deegree3/issues/1486  
(17:41) &lt;log-bot&gt;deegree3#1486 Test failures in current build of main branch [CI failing,tests]  
(17:41) &lt;log-bot&gt;deegree3#1486  dstenger opened this issue on 2023-04-17 16:16 * updated 2023-04-18 07:20 * 0 comments  
(17:48) - stenger quit (Quit: Client closed)  
(17:48) &lt;tfr&gt;PR https://github.com/deegree/deegree3/pull/1395 may give some hints to identify the root cause.  
(17:48) &lt;log-bot&gt;deegree3#1395 CLOSED NOT-MERGEABLE Make decimal places of numeric values in GetFeatureInfo for cover configurable [enhancement,WMS,schema change]  
(17:48) &lt;log-bot&gt;deegree3#1395  stephanr wants to merge 4 commits (9 files) from gritGmbH:enhancement/cov-gfi-configurable-rounding-TT_10331  
(17:48) &lt;log-bot&gt;deegree3#1395  build success at 2022-11-16 19:23 see https://buildserver.deegree.org/job/pull-request/job/PR-1395/9/display/redirect  
(17:50) - stenger joined  
(17:50) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1477  
(17:50) &lt;log-bot&gt;deegree3#1477 Add bbox_cache.properties per SQLFeatureStore [enhancement,WFS]  
(17:50) &lt;log-bot&gt;deegree3#1477  julianzz98 wants to merge 4 commits (4 files) from lat-lon:bboxCachePerFeatureStore-16-8821  
(17:50) &lt;log-bot&gt;deegree3#1477  build failure at 2023-04-06 07:59 see https://buildserver.deegree.org/job/pull-request/job/PR-1477/4/display/redirect  
(17:57) &lt;tfr&gt;PR description and documentation needs some additional information about the use case  
(18:04) &lt;tfr&gt;Lets skip PR for now due to the broken CI and failing integration tests (issue #1486)  
(18:05) &lt;tfr&gt;Infrastructure topics  
(18:05) &lt;tfr&gt;https://github.com/deegree/infrastructure/issues/65  
(18:05) &lt;tfr&gt;for information JDK 11 and JDK 8 have been updated for Jenkins CI  
(18:05) &lt;stenger&gt;+1  
(18:05) &lt;StephanR&gt;+1  
(18:05) &lt;copierrj&gt;+1  
(18:06) &lt;tfr&gt;https://github.com/deegree/infrastructure/issues/61  
(18:06) &lt;StephanR&gt;https://github.com/deegree/infrastructure/issues/48  
(18:08) &lt;tfr&gt;issue #61 closed  
(18:08) &lt;StephanR&gt;Proposal i will change the server and provide an PR to document it  
(18:08) &lt;copierrj&gt;+1  
(18:08) &lt;tfr&gt;+1  
(18:08) &lt;stenger&gt;+1  
(18:09) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/63  
(18:09) &lt;copierrj&gt;+1  
(18:10) &lt;tfr&gt;+1  
(18:10) &lt;stenger&gt;+1  
(18:10) &lt;StephanR&gt;+1  
(18:10) &lt;copierrj&gt;merged  
(18:13) &lt;copierrj&gt;https://github.com/deegree/infrastructure/pull/62  
(18:13) &lt;tfr&gt;+1  
(18:13) &lt;copierrj&gt;+1  
(18:13) &lt;StephanR&gt;+1  
(18:13) &lt;stenger&gt;+1  
(18:13) &lt;copierrj&gt;merged  
(18:16) &lt;tfr&gt;https://sourceforge.net/p/deegree/mailman/message/37802374/  
(18:16) &lt;copierrj&gt;+1  
(18:16) &lt;tfr&gt;requested by Julian to access infrastructure project  
(18:16) &lt;tfr&gt;+1  
(18:16) &lt;StephanR&gt;+1  
(18:16) &lt;stenger&gt;+1  
(18:17) &lt;tfr&gt;which role for user julianzz98?  
(18:17) &lt;tfr&gt;role "write" added for user julianzz98   
(18:17) &lt;stenger&gt;https://sourceforge.net/p/deegree/mailman/message/37802360/  
(18:18) &lt;copierrj&gt;+1  
(18:18) &lt;stenger&gt;+1  
(18:18) &lt;StephanR&gt;+1  
(18:18) &lt;tfr&gt;same for user lgoltz, added to the repo with role "write"  
(18:19) &lt;tfr&gt;Let's conclude the meeting with the next meeting   
(18:20) - stenger quit (Quit: Client closed)  
(18:20) &lt;copierrj&gt;3th of May 17:00h-18:00h  
(18:20) &lt;copierrj&gt;3rd  
(18:20) &lt;julianzz[m]&gt;+1  
(18:20) &lt;tfr&gt;+1  
(18:20) &lt;StephanR&gt;+1  
(18:20) &lt;copierrj&gt;+1  
(18:20) - stenger joined  
(18:21) &lt;julianzz[m]&gt;bye  
(18:22) &lt;StephanR&gt;bye  
(18:23) &lt;copierrj&gt;bye  
