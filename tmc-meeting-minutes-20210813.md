# TMC Infrastructure Meeting Minutes 2021-08-13

(11:00) - You are now in #deegree  
(11:01) &lt;StephanR&gt;Hi  
(11:01) &lt;stenger&gt;Hi  
(11:02) - copierrj joined  
(11:04) - tfr42_ joined  
(11:05) &lt;StephanR&gt;Hi  
(11:05) &lt;tfr42_&gt;Hi  
(11:05) &lt;copierrj&gt;hi  
(11:05) &lt;stenger&gt;Hi  
(11:05) &lt;StephanR&gt;https://meet.google.com/ikn-hvgw-khz  
(11:07) &lt;tfr42_&gt;Ok, what's on our agenda for today?  
(11:07) &lt;tfr42_&gt;chat notes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20210730  
(11:07) &lt;tfr42_&gt;Any open issues?  
(11:08) &lt;tfr42_&gt;Migration of demo workspace  
(11:09) &lt;tfr42_&gt;Fixing integration tests (PR and demo workspaces)  
(11:09) &lt;stenger&gt;Migration of ogcri workspace  
(11:09) &lt;tfr42_&gt;and finally open requests  
(11:10) &lt;tfr42_&gt;including preparation of contribution of OGC API features  
(11:10) &lt;tfr42_&gt;anything else?  
(11:10) &lt;tfr42_&gt;OK, then let's the start with the workspaces  
(11:11) &lt;stenger&gt;https://github.com/deegree/infrastructure/issues/24  
(11:12) &lt;stenger&gt;https://github.com/deegree/infrastructure/pull/25  
(11:14) &lt;copierrj&gt;+1  
(11:14) &lt;StephanR&gt;+1  
(11:14) &lt;stenger&gt;+1  
(11:14) &lt;tfr42_&gt;+1  
(11:17) &lt;StephanR&gt;So we (@stenger / @Stephanr) will update the server after the meeting  
(11:17) &lt;StephanR&gt;merged  
(11:19) &lt;stenger&gt;https://github.com/deegree/deegree-workspaces/pull/4  
(11:19) &lt;stenger&gt;https://github.com/deegree/deegree-workspaces/pull/5  
(11:19) &lt;stenger&gt;https://github.com/deegree/deegree-workspaces/pull/6  
(11:20) &lt;StephanR&gt;https://www.deegree.org/demo/ mentions inspire Demo  
(11:25) &lt;StephanR&gt;As a proposal for the demo workspaces:  
(11:25) &lt;StephanR&gt;We should not take over the inspire-workspace for the time being (PR #5) and also remove it from the website because it is extremely outdated.  
(11:25) &lt;tfr42_&gt;I will send on the mailing lists asking users for a complete INSPIRE setup including data  
(11:27) &lt;StephanR&gt;For reference: Issue regarding of the removal of the workspaces from the main repo https://github.com/deegree/deegree3/issues/1063  
(11:29) &lt;tfr42_&gt;shall we vote on #4 and #6  
(11:29) &lt;copierrj&gt;+1  
(11:29) &lt;tfr42_&gt;+1  
(11:29) &lt;stenger&gt;+1  
(11:29) &lt;StephanR&gt;+1 (for #4/#6)  
(11:29) &lt;StephanR&gt;merged #4, #6  
(11:32) &lt;tfr42_&gt;Then next topic is fixed integration tests, the PR #1165 and #1160 haven been merged before this meeting  
(11:33) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1165  
(11:33) &lt;tfr42_&gt;But we should decide and vote on both   
(11:33) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1160  
(11:36) &lt;StephanR&gt;Is there a need to call ref.getReferencedObject() as the result is not used ?  
(11:36) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/327e7876b43c3885747840d5edc83df2940bc36a/deegree-core/deegree-core-cs/src/main/java/org/deegree/cs/refs/coordinatesystem/ProjectedCRSRef.java#L74  
(11:36) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1165/files#diff-0cb35afa569578924103e12001672040ba9b10e99a1138cc7f4334dcc9d103c8R87  
(11:44) &lt;tfr42_&gt;similar change we introduced with 3.4.10: https://github.com/deegree/deegree3/pull/1000/files  
(11:45) &lt;copierrj&gt;+1  
(11:45) &lt;StephanR&gt;+1  
(11:45) &lt;tfr42_&gt;+1  
(11:45) &lt;stenger&gt;+1  
(11:48) &lt;tfr42_&gt;let's continue with open pull requests  
(11:52) &lt;copierrj&gt;let's vote on https://github.com/deegree/deegree3/pull/1169  
(11:56) &lt;tfr42_&gt;https://github.com/deegree/deegree-maven-plugin/tree/master Added the info about the deprecation of the maven-plugin  
(11:57) &lt;StephanR&gt;+1  
(11:57) &lt;copierrj&gt;+1  
(11:57) &lt;tfr42_&gt;+1  
(11:57) &lt;stenger&gt;+1  
(11:59) &lt;tfr42_&gt;and shall we archive the deegree-maven-plugin repository?  
(11:59) &lt;StephanR&gt;+1  
(11:59) &lt;copierrj&gt;+1  
(11:59) &lt;stenger&gt;+1  
(12:00) &lt;tfr42_&gt;it's done  
(12:01) &lt;copierrj&gt;https://github.com/deegree/deegree3/pulls?q=is%3Aopen+is%3Apr+label%3A%22CI+and+build%22  
(12:02) &lt;tfr42_&gt;https://github.com/deegree/deegree3/pull/1089  
(12:08) &lt;copierrj&gt;+1  
(12:09) &lt;tfr42_&gt;+1  
(12:09) &lt;stenger&gt;+1  
(12:09) &lt;StephanR&gt;+1  
(12:09) &lt;StephanR&gt;merged  
(12:10) &lt;StephanR&gt;Note reagarding constant value https://github.com/deegree/deegree3/pull/1167#issuecomment-898348969  
(12:12) &lt;tfr42_&gt;Ok, I will upgrade the PR https://github.com/deegree/deegree3/pull/1167  
(12:12) &lt;StephanR&gt;Great, thanks  
(12:13) &lt;tfr42_&gt;Shall we prepare a release version?  
(12:13) &lt;copierrj&gt;+1  
(12:13) &lt;stenger&gt;+1  
(12:13) &lt;StephanR&gt;+1  
(12:13) &lt;tfr42_&gt;+1  
(12:14) &lt;tfr42_&gt;I will start the release build  
(12:14) &lt;tfr42_&gt;next TMC meeting?  
(12:15) &lt;StephanR&gt;Next meeting at 01.09.2021 11:00-12:00 CEST ?  
(12:15) &lt;copierrj&gt;+1  
(12:15) &lt;stenger&gt;+1  
(12:15) &lt;StephanR&gt;Next meeting at 10.09.2021 11:00-12:00 CEST ?  
(12:15) &lt;copierrj&gt;+1  
(12:15) &lt;stenger&gt;+1  
(12:15) &lt;StephanR&gt;+1  
(12:15) &lt;tfr42_&gt;+1  
(12:15) &lt;tfr42_&gt;Ok, then talk to you in 4 weeks  
(12:15) &lt;copierrj&gt;bye  
(12:16) - copierrj quit (Quit: Client closed)  
(12:16) &lt;tfr42_&gt;bye  
(12:16) &lt;stenger&gt;bye  
(12:16) - stenger quit (Quit: Client closed)  
(12:17) &lt;StephanR&gt;bye  
