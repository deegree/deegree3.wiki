# TMC Meeting Minutes 2026-04-01

(17:01) &lt;StephanR&gt;Hi  
(17:02) &lt;dstenger&gt;Hi  
(17:02) - julianzz98 joined  
(17:02) &lt;julianzz98&gt;Hi  
(17:03) &lt;StephanR&gt;Hi  
(17:03) &lt;StephanR&gt;https://meet.google.com/zqm-gddc-dhi  
(17:04) &lt;tfr42&gt;Hi  
(17:04) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/zqm-gddc-dhi  
(17:06) &lt;tfr42&gt;Hi and welcome to our deegree TMC meeting.  
(17:07) &lt;tfr42&gt;Chat log from last meeting  
(17:07) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260311  
(17:12) &lt;StephanR&gt;Regarding infrastructure, procedures are documented in https://github.com/deegree/infrastructure/  
(17:16) &lt;tfr42&gt;What is on our agenda for today?  
(17:16) &lt;tfr42&gt;PR with update for infrastructure  
(17:16) &lt;dstenger&gt;Reference implementation renewal  
(17:17) &lt;tfr42&gt;Feedback to user meeting at FOSSGIS conference  
(17:17) - copierrj joined  
(17:17) &lt;copierrj&gt;hi  
(17:17) &lt;tfr42&gt;Status of latest releases  
(17:17) &lt;StephanR&gt;Hi  
(17:17) &lt;StephanR&gt;https://meet.google.com/zqm-gddc-dhi  
(17:18) &lt;tfr42&gt;Decision on Copilot coding agent in github  
(17:21) &lt;tfr42&gt;We will start with the infrastructure for our build server  
(17:21) &lt;tfr42&gt;PR https://github.com/deegree/infrastructure/pull/118  
(17:21) &lt;tfr42&gt;this upgrades Jenkins to latest LTS version  
(17:22) &lt;copierrj&gt;+1  
(17:22) &lt;StephanR&gt;+1  
(17:22) &lt;julianzz98&gt;+1  
(17:23) &lt;tfr42&gt;+1  
(17:23) &lt;copierrj&gt;merged  
(17:23) &lt;dstenger&gt;+1  
(17:25) &lt;tfr42&gt;Jenkins plugins are updating right now  
(17:26) &lt;tfr42&gt;And the UI will restart now...  
(17:29) &lt;tfr42&gt;Still open is the migration of the nexus database...to catch up with the latestest  
(17:32) &lt;tfr42&gt;New issue added   
(17:32) &lt;tfr42&gt;https://github.com/deegree/infrastructure/issues/119  
(17:32) &lt;tfr42&gt;about migrating nexus to something elese  
(17:33) &lt;tfr42&gt;Next topic:  
(17:33) &lt;tfr42&gt;Decision on Copilot coding agent in github  
(17:33) &lt;tfr42&gt;opt-out yes or no?  
(17:35) &lt;tfr42&gt;https://github.com/organizations/deegree/settings/copilot/enable  
(17:35) &lt;StephanR&gt;https://github.com/organizations/deegree/settings/copilot/coding_agent  
(17:38) &lt;tfr42&gt;I do propose to opt-out by setting codepilot to "no repositories"  
(17:43) &lt;StephanR&gt;Side Note: I created an issue for infrastructure regarding update of central.deegree.org https://github.com/deegree/infrastructure/issues/120  
(17:43) &lt;tfr42&gt;I am in favour to opt-out for all repos  
(17:44) &lt;copierrj&gt;+1  
(17:44) &lt;StephanR&gt;+1 (i am fine either way, so selective and no are fine for me)  
(17:44) &lt;julianzz98&gt;+1  
(17:45) &lt;tfr42&gt;it is set on organisation level  
(17:45) &lt;tfr42&gt;Then next topic  
(17:45) &lt;tfr42&gt;for your information - at the user meeting at FOSSGIS conference 2026 the question was raised how to run deegree on kubernetes  
(17:46) &lt;tfr42&gt;and we created the issue  
(17:46) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1943  
(17:46) &lt;log-bot&gt;deegree3#1943 Provide helm chart for deegree webservices and ogcapi container [TMC discussion,OGCAPI,container]  
(17:46) &lt;log-bot&gt;deegree3#1943  tfr42 opened this issue on 2026-03-28 10:31 * updated 2026-03-28 11:31 * 1 comments  
(17:47) &lt;StephanR&gt;Draft https://github.com/deegree/deegree-helm/tree/fossgis-2026-goettingen-code-sprint  
(17:47) &lt;tfr42&gt;we added a new repo to the deegree organisation https://github.com/deegree/deegree-helm  
(18:03) &lt;StephanR&gt;So to sum up the discussion we agree, that the helm files are targeted as a starting point for developers and explicitly not as soluction for production use.  
(18:05) &lt;tfr42&gt;+1  
(18:05) &lt;dstenger&gt;+1  
(18:05) &lt;copierrj&gt;+1  
(18:06) &lt;StephanR&gt;+1  
(18:06) &lt;julianzz98&gt;+1  
(18:07) &lt;tfr42&gt;Until May 9th the reference implementation renewal has to be done  
(18:08) &lt;julianzz98&gt;Do you agree to use the latest version of deegree webservices 3.6.7 and deegree ogcapi 2.0.4?  
(18:08) &lt;julianzz98&gt;+1  
(18:08) &lt;StephanR&gt;+1  
(18:08) &lt;tfr42&gt;+1  
(18:08) &lt;dstenger&gt;+1  
(18:09) &lt;copierrj&gt;+1  
(18:10) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1934  
(18:10) &lt;log-bot&gt;deegree3#1934 Fixed passing ActionParams to JSF beans with CDI on Jakarta EE web profile container [bug,console]  
(18:10) &lt;log-bot&gt;deegree3#1934  tfr42 wants to merge 1 commits (6 files) from lat-lon:fix/passingParamsCDI-1919  
(18:10) &lt;log-bot&gt;deegree3#1934  build success at 2026-03-13 16:42 see https://buildserver.deegree.org/job/pull-request/job/PR-1934/4/display/redirect  
(18:14) &lt;julianzz98&gt;-1  
(18:15) &lt;dstenger&gt;0  
(18:15) &lt;dstenger&gt;will be postponed as further testing is required  
(18:15) &lt;tfr42&gt;+1 (tests on Jetty were successful)  
(18:16) &lt;StephanR&gt;0  
(18:16) &lt;copierrj&gt;-1  
(18:16) &lt;tfr42&gt;Ok, then let's postpone this PR to the next meeting. And we need a volunteer for testing.  
(18:16) &lt;julianzz98&gt;I will do further tests and document them in the issue/pr  
(18:16) &lt;tfr42&gt;+1  
(18:18) &lt;tfr42&gt;Final topic -  how to prepare a  test setup with docker compose including all the supported databases Postgres, Oracle, MS SQL Server  
(18:18) &lt;tfr42&gt;We have currently   
(18:18) &lt;tfr42&gt;https://github.com/copierrj/deegree-docker-compose/blob/main/docker-compose.yaml  
(18:18) &lt;tfr42&gt;https://github.com/tfr42/deegree-docker/blob/main/docker-compose.yaml  
(18:27) &lt;tfr42&gt;If there is an test setup with oracle  
(18:27) &lt;tfr42&gt;This is highly appreciated  
(18:27) &lt;tfr42&gt;Next meeting?  
(18:28) &lt;tfr42&gt;April 15th 17 CEST?  
(18:28) &lt;StephanR&gt;+1  
(18:28) &lt;copierrj&gt;+1  
(18:28) &lt;dstenger&gt;+1  
(18:28) &lt;tfr42&gt;+1  
(18:28) &lt;julianzz98&gt;+1  
(18:42) &lt;tfr42&gt;Thanks... talk to you soon  
