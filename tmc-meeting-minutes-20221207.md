# TMC Meeting Minutes 2022-12-07

(17:00) &lt;stenger&gt;Hi  
(17:00) &lt;stenger&gt;Hi  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;tfr42[m]&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/jnc-qwiw-ssn  
(17:05) - copierrj joined  
(17:05) &lt;copierrj&gt;hi  
(17:05) &lt;StephanR&gt;Hi  
(17:05) &lt;StephanR&gt;https://meet.google.com/jnc-qwiw-ssn  
(17:05) &lt;copierrj&gt;i won't be able to attend to the meeting tody  
(17:05) &lt;copierrj&gt;today  
(17:06) &lt;copierrj&gt;sorry about that  
(17:06) &lt;tfr42[m]&gt;Can we do some PR merging without you?=  
(17:07) &lt;StephanR&gt;Maybe also only the simpler ones ?  
(17:07) &lt;copierrj&gt;sure  
(17:07) &lt;tfr42[m]&gt;OK  
(17:07) &lt;tfr42[m]&gt;will you be able to attend next week?  
(17:07) &lt;copierrj&gt;yes, i'll put it on my calendar  
(17:08) &lt;tfr42[m]&gt;OK  
(17:08) &lt;copierrj&gt;see you later  
(17:08) &lt;copierrj&gt;bye  
(17:09) &lt;StephanR&gt;see you next week  
(17:09) - copierrj quit (Client Quit)  
(17:09) &lt;tfr42[m]&gt;bye  
(17:09) &lt;tfr42[m]&gt;Then let's collect PR we are going to review  
(17:09) - log-bot joined  
(17:12) &lt;StephanR&gt;As a test today, a chatlog bot will be enabled that will create a logfiles and also provides details for pull-requests and issues to the chat  
(17:17) &lt;tfr42[m]&gt;https://github.com/deegree/deegree3/pull/1407  
(17:17) &lt;log-bot&gt;deegree3#1407 Add support for rectangular (box-styled) halo [enhancement,WMS]  
(17:17) &lt;log-bot&gt;deegree3#1407  stephanr wants to merge 4 commits (10 files) from gritGmbH:enhancement/box-styled-halo-83  
(17:17) &lt;log-bot&gt;deegree3#1407  build success at 2022-11-30 19:02 see https://buildserver.deegree.org/job/pull-request/job/PR-1407/11/display/redirect  
(17:27) &lt;tfr42[m]&gt;https://github.com/deegree/deegree3/pull/1407/files#diff-829fc80210936c6668de23c4bd6637e9ca110dbc4366220dbbad4505d60e29f2R877  
(17:29) &lt;StephanR&gt;As discussed I would suggest to check if it is possible to use a dependency for the font.  
(17:29) &lt;StephanR&gt;And there seems to be a encoding issue in the diff preview  
(17:30) &lt;StephanR&gt;I suggest to postpone this pull-request  
(17:32) &lt;tfr42[m]&gt;OK, agreed  
(17:32) &lt;tfr42[m]&gt;Let's skip it for today and move on to the next PR  
(17:33) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1414  
(17:33) &lt;log-bot&gt;deegree3#1414 Enable support for 4-band raster data with GdalLayer [bug,WMS]  
(17:33) &lt;log-bot&gt;deegree3#1414  stephanr wants to merge 1 commits (2 files) from gritGmbH:enhancement/four-band-gdallayer-rework-pr-1067  
(17:33) &lt;log-bot&gt;deegree3#1414  build success at 2022-11-30 18:52 see https://buildserver.deegree.org/job/pull-request/job/PR-1414/8/display/redirect  
(17:37) &lt;StephanR&gt;+1  
(17:40) &lt;tfr42[m]&gt;+1  
(17:40) &lt;stenger&gt;+1  
(17:41) &lt;tfr42[m]&gt;merged  
(17:41) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1417  
(17:41) &lt;log-bot&gt;deegree3#1417 Register True-Type fonts at workspace startup [enhancement,WMS,workspace]  
(17:41) &lt;log-bot&gt;deegree3#1417  stephanr wants to merge 3 commits (6 files) from gritGmbH:enhancement/add-font-loader  
(17:41) &lt;log-bot&gt;deegree3#1417  build success at 2022-11-30 18:51 see https://buildserver.deegree.org/job/pull-request/job/PR-1417/7/display/redirect  
(17:43) &lt;StephanR&gt;postponed for next meeting  
(17:44) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1419  
(17:44) &lt;log-bot&gt;deegree3#1419 Remove jettison from dependencies [enhancement,dependencies]  
(17:44) &lt;log-bot&gt;deegree3#1419  stephanr wants to merge 1 commits (1 files) from gritGmbH:enhancement/remove-jettison  
(17:44) &lt;log-bot&gt;deegree3#1419  build success at 2022-11-30 18:41 see https://buildserver.deegree.org/job/pull-request/job/PR-1419/6/display/redirect  
(17:44) &lt;tfr42[m]&gt;Agreed  
(17:45) &lt;StephanR&gt;+1 (#1419)  
(17:45) &lt;stenger&gt;+1  
(17:45) &lt;tfr42[m]&gt;+1  
(17:45) &lt;tfr42[m]&gt;merged  
(17:45) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1421  
(17:45) &lt;log-bot&gt;deegree3#1421 NOT-MERGEABLE Make last glyph of font reachable for point rendering [bug,WMS]  
(17:45) &lt;log-bot&gt;deegree3#1421  stephanr wants to merge 3 commits (20 files) from gritGmbH:bugfix/last-font-symbol-unreachable  
(17:45) &lt;log-bot&gt;deegree3#1421  build success at 2022-11-10 09:16 see https://buildserver.deegree.org/job/pull-request/job/PR-1421/3/display/redirect  
(17:46) &lt;StephanR&gt;postponed for rebase  
(17:46) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1424  
(17:46) &lt;log-bot&gt;deegree3#1424 NOT-MERGEABLE Fix conversation of foot within unit of measure handling [bug,WMS]  
(17:46) &lt;log-bot&gt;deegree3#1424  stephanr wants to merge 1 commits (1 files) from gritGmbH:bugfix/unit-of-measure-foot  
(17:46) &lt;log-bot&gt;deegree3#1424  build success at 2022-11-30 18:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1424/4/display/redirect  
(17:47) &lt;StephanR&gt;deegree3#1424 is mergable in the UI  
(17:51) &lt;StephanR&gt;+1  
(17:51) &lt;tfr42[m]&gt;+1  
(17:52) &lt;stenger&gt;+1  
(17:52) &lt;tfr42[m]&gt;merged  
(17:53) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1428  
(17:53) &lt;log-bot&gt;deegree3#1428 Speed up transcoding SVG to Image [enhancement,WMS]  
(17:53) &lt;log-bot&gt;deegree3#1428  stephanr wants to merge 1 commits (2 files) from gritGmbH:enhancement/speedup-svg-transcoding  
(17:53) &lt;log-bot&gt;deegree3#1428  build success at 2022-11-30 18:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1428/3/display/redirect  
(17:56) &lt;tfr42[m]&gt;+1  
(17:56) &lt;StephanR&gt;+1  
(17:58) &lt;stenger&gt;+1  
(17:58) &lt;tfr42[m]&gt;merged  
(17:58) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1202  
(17:58) &lt;log-bot&gt;deegree3#1202 NOT-MERGEABLE Fix wrong placement of symbols when using anchoredsymbol [bug,duplicate]  
(17:58) &lt;log-bot&gt;deegree3#1202  dstenger wants to merge 44 commits (187 files) from lat-lon:bugfix/rendering-fixes-dee-274-200-7692  
(17:58) &lt;log-bot&gt;deegree3#1202  build error at 2022-10-19 12:12 see https://buildserver.deegree.org/job/pull-request/job/PR-1202/80/display/redirect  
(18:05) &lt;stenger&gt;I propose to close this PR as all content was re-worked and migrated to other pull requests.  
(18:05) &lt;tfr42[m]&gt;OK, agreed  
(18:05) &lt;tfr42[m]&gt;+1  
(18:05) &lt;StephanR&gt;+1  
(18:05) &lt;stenger&gt;+1  
(18:06) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1293  
(18:06) &lt;log-bot&gt;deegree3#1293 Extend the loader tool with the option to print a statics over each processed feature type [enhancement,tools]  
(18:06) &lt;log-bot&gt;deegree3#1293  stephanr wants to merge 2 commits (7 files) from gritGmbH:enhancement/gml-tool-add-statistics  
(18:06) &lt;log-bot&gt;deegree3#1293  build success at 2022-11-30 19:15 see https://buildserver.deegree.org/job/pull-request/job/PR-1293/40/display/redirect  
(18:08) &lt;stenger&gt;+1  
(18:08) &lt;tfr42[m]&gt;+1  
(18:08) &lt;StephanR&gt;+1  
(18:09) &lt;tfr42[m]&gt;merged  
(18:09) &lt;tfr42[m]&gt;OK, that's is for today.  
(18:09) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1390  
(18:09) &lt;log-bot&gt;deegree3#1390 Make report file configurable in the loader tool [enhancement,tools]  
(18:09) &lt;log-bot&gt;deegree3#1390  stephanr wants to merge 3 commits (7 files) from gritGmbH:enhancement/gml-tool-configurable-report-file  
(18:09) &lt;log-bot&gt;deegree3#1390  build success at 2022-11-30 19:13 see https://buildserver.deegree.org/job/pull-request/job/PR-1390/10/display/redirect  
(18:11) &lt;StephanR&gt;only change in comparsion to #1293 is https://github.com/deegree/deegree3/pull/1390/commits/830661f831e59600b51189493fe641478161da0f  
(18:11) &lt;StephanR&gt;+1  
(18:11) &lt;stenger&gt;+1  
(18:12) &lt;tfr42[m]&gt;+1  
(18:12) &lt;tfr42[m]&gt;merged  
(18:12) &lt;tfr42[m]&gt;Ok, next meeting will be a regular TMC meeting   
(18:13) &lt;tfr42[m]&gt;Wednesday 2022-12-14, 1700-1800 CET  
(18:13) &lt;stenger&gt;+1  
(18:13) &lt;StephanR&gt;+1  
(18:13) &lt;tfr42[m]&gt;Thanks  
(18:14) &lt;tfr42[m]&gt;See you next week  
(18:14) &lt;tfr42[m]&gt;bye  
(18:15) &lt;stenger&gt;Bye  

