# TMC Meeting Minutes 2022-06-01

(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;tfr42&gt;Do we have a voice channel already?  
(17:01) &lt;StephanR&gt;https://meet.google.com/ubj-mmsu-tcd  
(17:01) &lt;StephanR&gt;Not yet, but i created one  
(17:05) &lt;tfr42&gt;Here is the chat log of the last TMC meeting and code sprint  
(17:05) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220512  
(17:23) &lt;tfr42&gt;To finalize the work done during the workspace there is one PR to get merged before we continue  
(17:23) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1343  
(17:24) &lt;tfr42&gt;and two build jobs to get fine tuned on https://buildserver.deegree.org/  
(17:25) &lt;tfr42&gt;https://buildserver.deegree.org/job/deegree-3.5-publish  
(17:26) &lt;tfr42&gt;That build jobs needs further refinement to publish the schema files under the new URL  
(17:30) &lt;tfr42&gt;Things to be done to get it working  
(17:30) &lt;tfr42&gt;Adding the Jenkinsfile to the infrastructure github project  
(17:31) &lt;tfr42&gt;https://github.com/deegree/infrastructure  
(17:32) &lt;StephanR&gt;As proposal to use a subfolder like jenkins/deegree-3.4-publish/Jenkinsfile  
(17:32) &lt;StephanR&gt;As proposal to use a subfolder like jenkins/deegree-3.5-publish/Jenkinsfile  
(17:32) &lt;copierrj&gt;+1  
(17:33) &lt;StephanR&gt;+1  
(17:33) &lt;tfr42&gt;+1  
(17:33) &lt;stenger&gt;+1  
(17:33) &lt;tfr42&gt;shall we do a clean up in https://github.com/deegree/infrastructure/branches?  
(17:33) &lt;StephanR&gt;+1 for all merged branches  
(17:33) &lt;copierrj&gt;+1  
(17:33) &lt;stenger&gt;+1  
(17:33) &lt;tfr42&gt;+1  
(17:34) &lt;tfr42&gt;We will delete all merged branches  
(17:35) &lt;StephanR&gt;All merged branches are now removed  
(17:36) &lt;StephanR&gt;I will prepare a pull request for next tmc meeting to include the publish job into the infrastructure repository  
(17:36) &lt;tfr42&gt;Ok, great  
(17:36) &lt;tfr42&gt;Shall we continue with voting on the important PR   
(17:37) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1343  
(17:38) &lt;copierrj&gt;+1  
(17:39) &lt;tfr42&gt;+1  
(17:39) &lt;StephanR&gt;+1  
(17:39) &lt;stenger&gt;+1  
(17:40) &lt;tfr42&gt;merged  
(17:41) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1342  
(17:41) &lt;stenger&gt;+1  
(17:42) &lt;copierrj&gt;+1  
(17:42) &lt;StephanR&gt;+1  
(17:42) &lt;tfr42&gt;+1  
(17:43) &lt;StephanR&gt;merged  
(17:45) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1344  
(17:48) - copierrj quit (Quit: Client closed)  
(17:49) - copierrj joined  
(17:51) &lt;tfr42&gt;rebase issued ... waiting for Jenkins to build the PR  
(17:59) &lt;tfr42&gt;Outcome of the discussion about https://github.com/deegree/deegree3/issues/1248 is to switch to logback instead log4j2   
(18:01) &lt;tfr42&gt;The TMC has the notion to move from Apache Log4j2 Version 2.x to logback as the default logging provider.  
(18:01) &lt;tfr42&gt;The handbook shall include a short description how to replace logback with the prefered logging framework by users.  
(18:01) &lt;tfr42&gt;added to https://github.com/deegree/deegree3/issues/1248  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;stenger&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;tfr42&gt;This change will affect the 3.5 line only.  
(18:05) &lt;StephanR&gt;Would it be ok to run the 3.5-SNAPSHOT jenkins publishing job before the merge ?  
(18:05) &lt;copierrj&gt;+1  
(18:05) &lt;stenger&gt;+1  
(18:06) &lt;tfr42&gt;+1  
(18:06) &lt;StephanR&gt;+1  
(18:06) &lt;tfr42&gt;Ok, then next meeting?  
(18:07) &lt;tfr42&gt;Next meeting Wednesday 2022-06-15 1600-1700 CEST?  
(18:07) &lt;stenger&gt;+1  
(18:07) &lt;StephanR&gt;+1  
(18:07) &lt;copierrj&gt;+1  
(18:07) &lt;tfr42&gt;+1  
(18:09) &lt;copierrj&gt;bye  
(18:09) &lt;tfr42&gt;bye  
(18:09) &lt;StephanR&gt;bye  
(18:10) &lt;stenger&gt;bye  
