# TMC Meeting Minutes 2020-09-25

(11:02) &lt;copierrj&gt;hi  
(11:02) &lt;StephanR&gt;Hi  
(11:03) - tfr42 joined  
(11:04) &lt;tfr42&gt;hi  
(11:04) &lt;StephanR&gt;Hi  
(11:05) &lt;copierrj&gt;hi  
(11:05) &lt;tfr42&gt;Voice channel for todayhttps://hangouts.google.com/call/Hfl91Eilkbnt7setACn2ACEI  
(11:05) &lt;tfr42&gt;Voice channel for today https://hangouts.google.com/call/Hfl91Eilkbnt7setACn2ACEI  
(11:08) &lt;tfr42&gt;ok, chat log from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20200911  
(11:08) &lt;tfr42&gt;Open issues/tasks  
(11:09) &lt;copierrj&gt;build issue  
(11:11) &lt;StephanR&gt;https://buildserver.deegree.org/blue/organizations/jenkins/deegree-3.4%2Fpull-request/activity  
(11:16) &lt;tfr42&gt;number of build processors is configured to 2  
(11:16) &lt;tfr42&gt;the quite period is set to 5 secs  
(11:18) &lt;tfr42&gt;number reduced to 1 to avoid parallel execution  
(11:24) &lt;tfr42&gt;connection is broken  
(11:24) &lt;copierrj&gt;tfr42 are you still there?  
(11:25) &lt;tfr42&gt;chat still works  
(11:25) &lt;tfr42&gt;anyhow the changes to the Jenkins configuration are applied  
(11:26) &lt;copierrj&gt;nice  
(11:26) &lt;copierrj&gt;are you trying to reconnect to the voice channel  
(11:26) &lt;copierrj&gt;?  
(11:26) &lt;tfr42&gt;back again  
(11:27) &lt;tfr42&gt;Ok, besides the build problem in parallel executions  
(11:28) &lt;tfr42&gt;on master branch the unit tests still fail  
(11:28) &lt;tfr42&gt;see https://buildserver.deegree.org/job/deegree-3.4-openjdk8/org.deegree$deegree-resource-deps-tests/124/testReport/  
(11:30) &lt;StephanR&gt;i changed https://buildserver.deegree.org/job/deegree-3.4-master/ to use adopt jdk8  
(11:31) &lt;copierrj&gt;let's give it a try!  
(11:32) - oellph joined  
(11:34) &lt;copierrj&gt;our maven build command for master: Maven:  -B -f /home/hudson/hudson-home/jobs/deegree-3.4-master/workspace/pom.xml -Pintegration-tests,oracle,mssql,handbook clean deploy  
(11:34) - oellph quit (Remote host closed the connection)  
(11:35) &lt;copierrj&gt;this is different from the one in the Jenkinsfile  
(11:35) &lt;tfr42&gt;I created a new job https://buildserver.deegree.org/job/deegree3.4-pipeline/  
(11:39) &lt;tfr42&gt;Are you assuming that there are unit tests in the integration-tests profile?  
(11:39) &lt;StephanR&gt;Jes, i think that there are unit tests  
(11:40) &lt;tfr42&gt;if yes, I propose to move these unit tests to a different module  
(11:40) &lt;tfr42&gt;or to enable then in integration-tests profile  
(11:40) &lt;StephanR&gt;But there my also are unit tests for the oracle profile which are currently skipped in jenkinsfile  
(11:40) &lt;StephanR&gt;https://github.com/deegree/deegree3/tree/master/deegree-core/deegree-core-sqldialect/deegree-sqldialect-oracle/src/test/java/org/deegree/sqldialect/oracle/sdo  
(11:42) &lt;tfr42&gt;the profile is active in both steps  
(11:42) &lt;tfr42&gt;  sh 'mvn -B -C -q clean test -Poracle,mssql'  
(11:42) &lt;tfr42&gt;sh 'mvn -B -C -fae -Dskip.unit.tests=true verify -Pintegration-tests,oracle,mssql'  
(11:43) &lt;tfr42&gt;so only unit tests in integration-tests modules may be skipped  
(11:43) &lt;tfr42&gt;that can be checked  
(11:44) &lt;StephanR&gt;From having a seconf look at the files, it look likes no java unit tests are under deegree-tests  
(11:51) &lt;tfr42&gt;I propose to join the two steps into a single step using the profile integration-tests  
(11:51) &lt;tfr42&gt;and later we investigate what needs to be done to fix the integration-tests  
(11:52) &lt;tfr42&gt;do you agree  
(11:52) &lt;tfr42&gt;?  
(11:52) &lt;copierrj&gt;+1  
(11:52) &lt;StephanR&gt;i think that would be a good idea, at least at the moment. so that we can investigate the problems better  
(11:52) &lt;StephanR&gt;+1  
(11:53) &lt;tfr42&gt;ok will commit directly to master  
(11:53) &lt;tfr42&gt;I think in this case it's ok?  
(11:54) &lt;StephanR&gt;ok  
(11:54) &lt;copierrj&gt;+1  
(11:54) &lt;tfr42&gt;Next meeting  
(11:54) &lt;tfr42&gt;in two weeks  
(11:54) &lt;copierrj&gt;or earlier?  
(11:55) &lt;tfr42&gt;next weekk friday would be ok for me  
(11:55) &lt;tfr42&gt;11-12?  
(11:55) &lt;copierrj&gt;me2  
(11:55) &lt;copierrj&gt;2nd of october?  
(11:56) &lt;tfr42&gt;ok for me  
(11:56) &lt;tfr42&gt;+1  
(11:56) &lt;copierrj&gt;+1  
(11:56) &lt;StephanR&gt;+1  
(11:58) &lt;copierrj&gt;bye  
(11:58) &lt;StephanR&gt;bye  