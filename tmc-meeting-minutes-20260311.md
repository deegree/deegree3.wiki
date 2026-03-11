# TMC Meeting Minutes 2026-03-11

(17:01) &lt;dstenger&gt;Hi  
(17:01) &lt;julianzz98&gt;hi  
(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/bvq-nyqs-amk  
(17:04) - tfr42 joined  
(17:04) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/bvq-nyqs-amk  
(17:07) &lt;StephanR&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260225  
(17:12) - copierrj joined  
(17:12) &lt;copierrj&gt;hi  
(17:12) &lt;StephanR&gt;Hi  
(17:12) &lt;StephanR&gt;https://meet.google.com/bvq-nyqs-amk  
(17:14) &lt;tfr42&gt;Hello and welcome to our TMC meeting  
(17:14) &lt;tfr42&gt;Are there any open tasks from last meeting?  
(17:15) &lt;tfr42&gt;And what is on our agenda for today?  
(17:16) &lt;StephanR&gt;https://buildserver.deegree.org/blue/organizations/jenkins/pull-request/detail/PR-1938/3/pipeline/93  
(17:25) &lt;StephanR&gt;- pr for deegree-ogcapi  
(17:25) &lt;StephanR&gt;- pr for deegree3  
(17:27) &lt;tfr42&gt;Todo for next TMC meeting: Jenkins requires an update https://www.jenkins.io/changelog-stable/  
(17:27) &lt;dstenger&gt;- FOSSGIS 2026 conference  
(17:29) &lt;dstenger&gt;Let's start with topic: FOSSGIS 2026 conference  
(17:30) &lt;dstenger&gt;There will be a deegree user meeting on Thursday, the 26th of March at 11:00 CET  
(17:32) &lt;julianzz98&gt;I will check, if the slides are up to date  
(17:32) &lt;StephanR&gt;Great  
(17:32) &lt;tfr42&gt;Ok, thanks  
(17:35) &lt;tfr42&gt;Other community events this year  
(17:35) &lt;tfr42&gt;https://2026.europe.foss4g.org/call-for-proposals/general-program/  
(17:35) &lt;tfr42&gt;FOSS4G Europe 2026 in Romania  
(17:37) &lt;tfr42&gt;And there is the FOSS4G 2026 in Hiroshima, Japan  
(17:37) &lt;tfr42&gt;https://2026.foss4g.org/en/call-for-papers/general-sessions/  
(17:37) &lt;tfr42&gt;CfP is still open until 16th of March  
(17:45) &lt;dstenger&gt;I am thinking about joining FOSS4G Europe 2026 in Romania. I will hand in a proposal if I decide to go there.  
(17:46) &lt;julianzz98&gt;github.com/deegree/deegree-ogcapi/pull/196  
(17:46) &lt;julianzz98&gt;https://github.com/deegree/deegree-ogcapi/pull/196  
(17:46) &lt;log-bot&gt;deegree-ogcapi#196 Add configuration to set custom value for query parameter 'limit' [documentation,feature]  
(17:46) &lt;log-bot&gt;deegree-ogcapi#196  julianzz98 wants to merge 2 commits (12 files) from lat-lon:feature/configurableLimitParam-1288  
(17:46) &lt;log-bot&gt;deegree-ogcapi#196  build success at 2026-03-11 15:53 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-196/1/display/redirect  
(17:49) &lt;StephanR&gt;+1  
(17:49) &lt;copierrj&gt;+1  
(17:50) &lt;dstenger&gt;+1  
(17:52) &lt;tfr42&gt;+1  
(17:52) &lt;copierrj&gt;merged  
(17:52) &lt;StephanR&gt;https://github.com/deegree/deegree-ogcapi/pull/194 / https://github.com/deegree/deegree-ogcapi/pull/195  
(17:52) &lt;log-bot&gt;deegree-ogcapi#194 NOT-MERGEABLE Added additional variant of deegree ogcapi webapp without supported JDBC drivers and one with all drivers [enhancement,build]  
(17:52) &lt;log-bot&gt;deegree-ogcapi#194  stephanr wants to merge 3 commits (5 files) from gritGmbH:enhancement/webapp-variants  
(17:52) &lt;log-bot&gt;deegree-ogcapi#194  build success at 2026-03-11 15:22 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-194/4/display/redirect  
(17:52) &lt;log-bot&gt;deegree-ogcapi#195 NOT-MERGEABLE Added additional variant of deegree ogcapi webapp without supported JDBC drivers and one with all drivers [enhancement,build]  
(17:52) &lt;log-bot&gt;deegree-ogcapi#195  stephanr wants to merge 4 commits (5 files) from gritGmbH:enhancement/webapp-variants-b  
(17:52) &lt;log-bot&gt;deegree-ogcapi#195  build success at 2026-03-11 15:22 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-195/1/display/redirect  
(18:04) &lt;StephanR&gt;So TMC discussion is in favor of -all so i suggest to drop #194 and continue to vote on #195  
(18:05) &lt;copierrj&gt;+1 (-all)  
(18:06) &lt;tfr42&gt;+1 (-all)  
(18:06) &lt;dstenger&gt;+1 (all)  
(18:06) &lt;julianzz98&gt;+1 (all)  
(18:06) &lt;StephanR&gt;+1 (-all)  
(18:06) &lt;copierrj&gt;merged  
(18:07) &lt;copierrj&gt;195  
(18:08) &lt;tfr42&gt;The container image shall be named "deegree-ogcapi" and contains deegree-ogcapi-all WAR file. There shall be NO container image for "-no-driver" as it won't have any additional value for users.  
(18:08) &lt;copierrj&gt;+1  
(18:08) &lt;StephanR&gt;+1  
(18:08) &lt;tfr42&gt;+1  
(18:09) &lt;dstenger&gt;0  
(18:18) &lt;StephanR&gt;So i would suggest to update the readme for the docker hub of deegree-ogcapi-* to state that these are dreprecated in favor of deegree-ogcapi.  
(18:19) &lt;copierrj&gt;+1  
(18:19) &lt;StephanR&gt;+1  
(18:19) &lt;julianzz98&gt;+1  
(18:19) &lt;dstenger&gt;+1  
(18:20) &lt;tfr42&gt;The docker hub repos deegree-ogcapi-postgres, deegree-ogcapi-oracle and deegree-ogcapi-mssql shall be set do deprecated and only the repo deegree-ogcapi shall be used.  
(18:20) &lt;tfr42&gt;The readme file for each repo shall have this information that no further updates are pushed to these repos. Only deegree-ogcapi will be updated in the future  
(18:20) &lt;StephanR&gt;+1  
(18:21) &lt;dstenger&gt;+1  
(18:21) &lt;julianzz98&gt;+1  
(18:21) &lt;copierrj&gt;+1  
(18:21) &lt;tfr42&gt;I can apply the changes.  
(18:22) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1940  
(18:22) &lt;log-bot&gt;deegree3#1940 Include all database drivers available trhough maven central in webservices and its variants [TMC discussion]  
(18:22) &lt;log-bot&gt;deegree3#1940  stephanr wants to merge 2 commits (6 files) from gritGmbH:enhancement/webapp-driver-alignment  
(18:22) &lt;log-bot&gt;deegree3#1940  build success at 2026-03-11 16:19 see https://buildserver.deegree.org/job/pull-request/job/PR-1940/1/display/redirect  
(18:23) &lt;dstenger&gt;+1  
(18:24) &lt;copierrj&gt;+1  
(18:24) &lt;StephanR&gt;+1  
(18:25) &lt;julianzz98&gt;+1  
(18:25) &lt;copierrj&gt;merged  
(18:26) &lt;dstenger&gt;shall we create a release for deegree-ogcapi and deegree-webservices?  
(18:26) &lt;dstenger&gt;+1  
(18:26) &lt;StephanR&gt;+1  
(18:27) &lt;tfr42&gt;+1  
(18:27) &lt;julianzz98&gt;+1  
(18:27) &lt;copierrj&gt;+1  
(18:30) &lt;dstenger&gt;Next meeting in three weeks on 1st of April at 17-18 CEST?  
(18:30) &lt;tfr42&gt;+1  
(18:30) &lt;dstenger&gt;+1  
(18:30) &lt;StephanR&gt;+1  
(18:30) &lt;copierrj&gt;+1  
(18:30) &lt;julianzz98&gt;+1  
