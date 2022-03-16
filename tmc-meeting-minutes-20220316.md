# TMC Meeting Minutes 2022-03-16

(17:00) &lt;copierrj&gt;hi  
(17:00) &lt;StephanR&gt;Hi  
(17:00) - tfr42 joined  
(17:01) &lt;tfr42&gt;Hi  
(17:01) - stenger joined  
(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/wgg-drdt-asm  
(17:01) &lt;stenger&gt;Hi  
(17:06) &lt;StephanR&gt;Linkt to chat log from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220302  
(17:08) &lt;StephanR&gt;PR for Dependabot + Fix https://github.com/deegree/deegree3/pull/1296  
(17:09) &lt;tfr42&gt;Pick up the postponed PR from last TMC meeting  
(17:09) &lt;tfr42&gt;Any other topic or open tasks from last meeting?  
(17:10) &lt;tfr42&gt;Code sprint for release 3.5   
(17:10) &lt;tfr42&gt;FOSSGIS and FOSS4G conferences 2022  
(17:11) &lt;tfr42&gt;Build server status  
(17:11) &lt;tfr42&gt;and PR  
(17:11) &lt;tfr42&gt;Anything else?  
(17:12) &lt;tfr42&gt;Ok, then let's start with   
(17:12) &lt;tfr42&gt;1 - code sprint  
(17:13) &lt;tfr42&gt;The nuudle is online https://nuudel.digitalcourage.de/E4XO3mXWpsFfcWUq  
(17:13) &lt;tfr42&gt;Please enter your availability  
(17:16) &lt;tfr42&gt;Ok, then a short update to the OSGeo conferences in 2022  
(17:17) &lt;StephanR&gt;Archive of Fossgis2022 is here https://media.ccc.de/c/fossgis2022  
(17:20) &lt;tfr42&gt;A talk about deegree is posted to the FOSS4G 2022 in Florence  
(17:22) &lt;tfr42&gt;Build server issues  
(17:24) &lt;tfr42&gt;https://github.com/deegree/infrastructure/issues/32 - nexus needs update  
(17:24) &lt;tfr42&gt;https://github.com/deegree/infrastructure/issues/30 . jenkins needs update too  
(17:27) &lt;tfr42&gt;currently parallel builds seem to influence each other so down size the concurrent builder   
(17:29) &lt;StephanR&gt;I observed that with the PR's 1285-1294 which where created in an short amount of time failed on the first try, but could be build afterwards when restarted manually  
(17:29) &lt;tfr42&gt;current jenkins docker image jenkins/jenkins:2.289.2-lts-jdk11  
(17:30) &lt;tfr42&gt;Then let's continue with the list of open PR  
(17:30) &lt;tfr42&gt;any urgent or important PR to merge first?  
(17:31) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1296 H2  
(17:34) &lt;copierrj&gt;+1  
(17:34) &lt;stenger&gt;+1  
(17:34) &lt;StephanR&gt;+1  
(17:34) &lt;tfr42&gt;+1  
(17:34) &lt;copierrj&gt;merged  
(17:36) &lt;tfr42&gt;Open PR for deegree ogc api https://github.com/deegree/deegree-ogcapi/pull/28  
(17:36) &lt;tfr42&gt;still is failing  
(17:36) &lt;tfr42&gt;needs further checks why it fails  
(17:39) &lt;tfr42&gt;[ERROR] The specified user settings file does not exist: /var/jenkins_home/jobs/ogcapi-pr/branches/PR-28/workspace/settings.xml  
(17:39) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/blob/main/settings.xml  
(17:43) &lt;tfr42&gt;Possible is the location of the settings.xml file relative to the Jenkinsfile  
(17:46) &lt;tfr42&gt;Let's continue with PR for deegree webservices  
(17:48) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/819  
(17:50) &lt;stenger&gt;+1  
(17:50) &lt;copierrj&gt;+1  
(17:51) &lt;tfr42&gt;+1  
(17:51) &lt;StephanR&gt;+1  
(17:51) &lt;copierrj&gt;merged  
(17:52) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1022  
(17:57) &lt;copierrj&gt;added a comment  
(17:57) &lt;tfr42&gt;postponed to v3.5  
(17:57) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1026  
(17:58) &lt;tfr42&gt;+1  
(17:58) &lt;copierrj&gt;+1  
(17:58) &lt;StephanR&gt;+1  
(17:59) &lt;stenger&gt;+1  
(17:59) &lt;copierrj&gt;merged  
(18:00) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/843  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;tfr42&gt;+1  
(18:02) &lt;stenger&gt;+1  
(18:02) &lt;copierrj&gt;merged  
(18:03) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1035  
(18:06) &lt;copierrj&gt;+1  
(18:06) &lt;StephanR&gt;+1  
(18:06) &lt;tfr42&gt;+1  
(18:06) &lt;stenger&gt;+1  
(18:06) &lt;copierrj&gt;merged  
(18:07) &lt;tfr42&gt;Shall we prepare a bugfix release?  
(18:07) &lt;copierrj&gt;+1  
(18:07) &lt;tfr42&gt;3.4.27  
(18:07) &lt;stenger&gt;+1  
(18:07) &lt;tfr42&gt;+1  
(18:07) &lt;StephanR&gt;+1  
(18:08) &lt;tfr42&gt;OK, will be prepared asap  
(18:08) &lt;tfr42&gt;Next meeting 30 of March 2022  
(18:08) &lt;tfr42&gt;1700-1800   
(18:08) &lt;copierrj&gt;+1  
(18:09) &lt;stenger&gt;+1  
(18:09) &lt;StephanR&gt;+1  
(18:10) &lt;copierrj&gt;bye  
(18:10) &lt;StephanR&gt;bye  
(18:10) &lt;stenger&gt;Bye  
