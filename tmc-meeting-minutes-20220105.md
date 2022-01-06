# TMC Meeting Minutes 2022-01-05

(18:01) &lt;StephanR&gt;Hi  
(18:01) - copierrj joined  
(18:01) &lt;stenger&gt;Hi  
(18:01) &lt;copierrj&gt;hi  
(18:01) &lt;StephanR&gt;Hi  
(18:02) &lt;copierrj&gt;hi  
(18:02) &lt;StephanR&gt;https://meet.google.com/ceg-egpv-qso  
(18:03) - tfr42 joined  
(18:03) &lt;tfr42&gt;Hi  
(18:03) &lt;copierrj&gt;https://meet.google.com/ceg-egpv-qso  
(18:03) &lt;StephanR&gt;Hi  
(18:05) &lt;tfr42&gt;What is on our agenda for today?  
(18:06) &lt;StephanR&gt;- Log4j2  
(18:07) &lt;tfr42&gt;PR https://github.com/deegree/deegree3/pull/1254  
(18:07) &lt;tfr42&gt;and https://github.com/deegree/deegree3/pull/1257 and https://github.com/deegree/deegree3/pull/1258  
(18:08) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1250  
(18:09) &lt;stenger&gt;Similarity tests: https://github.com/deegree/deegree3/pull/1245  
(18:10) &lt;tfr42&gt;any more important PR to merge today?  
(18:10) &lt;stenger&gt;Acceptance tests: https://github.com/deegree/deegree3/pull/1153  
(18:11) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1237 and https://github.com/deegree/deegree3/pull/1136  
(18:11) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1242  
(18:12) &lt;tfr42&gt;Let's start with current status about the logging in deegree using log4j2  
(18:12) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1248  
(18:22) - jmckenna joined  
(18:23) &lt;tfr42&gt;Any comments or proposal are appreciated how to move on with deegree and logging frameworks   
(18:23) &lt;tfr42&gt;Please add it to issue #1248  
(18:24) &lt;tfr42&gt;I will add a chapter how to replace the log4j2 with another logging implementation like logback  
(18:25) &lt;copierrj&gt;great!  
(18:26) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1254  
(18:26) - jmckenna quit (Ping timeout: 256 seconds)  
(18:27) &lt;copierrj&gt;+1  
(18:27) &lt;StephanR&gt;+1  
(18:27) &lt;tfr42&gt;+1  
(18:27) &lt;stenger&gt;+1  
(18:27) &lt;copierrj&gt;merged  
(18:28) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1250\  
(18:35) &lt;StephanR&gt;in regard for svg/batik there is already a issue https://github.com/deegree/deegree3/issues/966  
(18:36) - jmckenna joined  
(18:38) &lt;copierrj&gt;new issue: https://github.com/deegree/deegree3/issues/1259  
(18:40) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1245  
(18:40) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1245  
(18:45) &lt;tfr42&gt;results of Jenkins is in https://buildserver.deegree.org/view/misc/job/deegree-3.4/job/pull-request/view/change-requests/job/PR-1245/8/testReport/  
(18:45) &lt;StephanR&gt;pipeline was https://buildserver.deegree.org/blue/organizations/jenkins/deegree-3.4%2Fpull-request/detail/PR-1245/8/pipeline  
(18:46) &lt;StephanR&gt;[INFO] Running org.deegree.services.wmts.WmtsGetTileSimilarityIT  
(18:46) &lt;StephanR&gt;[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.581 s - in org.deegree.services.wmts.WmtsGetTileSimilarityIT  
(18:47) &lt;copierrj&gt;+1  
(18:47) &lt;StephanR&gt;+1  
(18:47) &lt;stenger&gt;+1  
(18:47) &lt;copierrj&gt;merged  
(18:50) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1153  
(18:56) &lt;copierrj&gt;+1 (with remark regarding the name of the module)  
(18:56) &lt;stenger&gt;+1 with same remark  
(18:58) &lt;StephanR&gt;+1 (would prefere to have something like a readme to document which part of deegree will be tested with soapui)  
(18:58) &lt;tfr42&gt;+1 (with same remarks)  
(18:58) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1237  
(19:06) &lt;copierrj&gt;+1  
(19:06) &lt;stenger&gt;+1  
(19:07) &lt;StephanR&gt;+1  
(19:08) &lt;tfr42&gt;+1  
(19:08) &lt;copierrj&gt;merged  
(19:08) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1242  
(19:10) &lt;copierrj&gt;+1  
(19:11) &lt;tfr42&gt;+1  
(19:11) &lt;StephanR&gt;+1  
(19:11) &lt;stenger&gt;+1  
(19:11) &lt;copierrj&gt;merged  
(19:11) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1136  
(19:12) &lt;copierrj&gt;+1  
(19:12) &lt;StephanR&gt;+1  
(19:12) &lt;stenger&gt;+1  
(19:12) &lt;tfr42&gt;+1  
(19:12) &lt;copierrj&gt;merged  
(19:12) &lt;tfr42&gt;Ok, thank you. Shall we create release version 3.4.23?  
(19:13) &lt;tfr42&gt;+1  
(19:13) &lt;stenger&gt;+1  
(19:13) &lt;StephanR&gt;+1  
(19:13) &lt;copierrj&gt;+1  
(19:13) &lt;tfr42&gt;I will prepare the release version  
(19:14) &lt;StephanR&gt;thanks  
(19:16) &lt;copierrj&gt;next meeting: 19th of januari 17:00-18:00 CET  
(19:16) &lt;stenger&gt;+1  
(19:16) &lt;StephanR&gt;+1  
(19:16) &lt;copierrj&gt;+1  
(19:16) &lt;tfr42&gt;+1  
(19:16) &lt;tfr42&gt;OK, thanks and talk to you soon....  
(19:16) &lt;tfr42&gt;bye  
(19:17) &lt;stenger&gt;Bye  
(19:17) &lt;copierrj&gt;bye  
