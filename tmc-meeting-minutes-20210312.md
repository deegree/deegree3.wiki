# TMC Meeting Minutes 2021-03-12

(10:58) &lt;StephanR&gt;Hi  
(11:01) &lt;torfri&gt;Hi  
(11:01) - copierrj joined  
(11:02) &lt;copierrj&gt;hi  
(11:02) - stenger joined  
(11:02) &lt;stenger&gt;Hi  
(11:02) &lt;StephanR&gt;https://meet.google.com/zoz-tcig-zgo  
(11:02) &lt;StephanR&gt;Hi  
(11:04) &lt;torfri&gt;Ok, let's start  
(11:04) &lt;torfri&gt;what is on our agenda for today  
(11:04) &lt;torfri&gt;for sure we have to talk about the server migration from plaza to central  
(11:04) &lt;torfri&gt;https://github.com/deegree/deegree3/issues/1130  
(11:05) &lt;StephanR&gt;PR for the infrastructure repo https://github.com/deegree/infrastructure/pull/2  
(11:05) &lt;torfri&gt;and may be a current blocking issue for deegree as documented https://github.com/deegree/deegree3/issues/1064  
(11:07) &lt;StephanR&gt;meeting minutes of infrastructure meeting available at https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20210310  
(11:11) &lt;torfri&gt;starting with the infrastructure  
(11:11) &lt;torfri&gt;and discussion the PR #2  
(11:13) &lt;torfri&gt;your votes for https://github.com/deegree/infrastructure/pull/2  
(11:13) &lt;stenger&gt;+1  
(11:13) &lt;StephanR&gt;+1  
(11:13) &lt;torfri&gt;+1  
(11:14) &lt;copierrj&gt;=1  
(11:14) &lt;copierrj&gt;+1  
(11:15) &lt;copierrj&gt;merged  
(11:20) &lt;StephanR&gt;curl --insecure -H "Host: schemas.deegree.org" "https://95.216.27.239/"  
(11:23) &lt;copierrj&gt;openssl s_client -connect 95.216.27.239:443  
(11:24) &lt;torfri&gt;PR was merged and services restartet  
(11:24) &lt;torfri&gt;PR was merged and services restarted  
(11:26) &lt;copierrj&gt;ProxyPreserveHost On  
(11:29) &lt;torfri&gt;ok, issue will be discussed later or on monday  
(11:29) &lt;torfri&gt;Let's talk about the issue regarding the INSPIRE schema files and the related PR  
(11:30) &lt;torfri&gt;https://github.com/deegree/deegree3/pull/1131  
(11:31) &lt;copierrj&gt;+1  
(11:32) &lt;StephanR&gt;+1  
(11:32) &lt;torfri&gt;+1  
(11:32) &lt;torfri&gt;the implementation is quite limited and is not resolving the enhancement as documented in https://github.com/deegree/deegree3/issues/1066  
(11:32) &lt;stenger&gt;+1  
(11:34) - al23 joined  
(11:34) - al23 left  
(11:36) &lt;StephanR&gt;+1  
(11:37) &lt;copierrj&gt;merged  
(11:39) &lt;torfri&gt;https://github.com/deegree/deegree3/pull/1123  
(11:40) &lt;stenger&gt;+1  
(11:40) &lt;torfri&gt;+1  
(11:40) &lt;StephanR&gt;+1  
(11:40) &lt;copierrj&gt;+1  
(11:40) &lt;torfri&gt;https://github.com/deegree/deegree3/pull/1095  
(11:40) &lt;copierrj&gt;emrged  
(11:41) &lt;copierrj&gt;merged  
(11:49) &lt;copierrj&gt;curl https://schemas.deegree.org --resolve schemas.deegree.org:443:95.216.27.239  
(11:50) &lt;torfri&gt;PR #1095 added comment  
(11:50) &lt;torfri&gt;anything else?  
(11:52) &lt;torfri&gt;then let's postpone this PR  
(11:52) &lt;torfri&gt;what about https://github.com/deegree/deegree3/pull/1118  
(12:01) &lt;stenger&gt;0  
(12:01) &lt;copierrj&gt;postphone  
(12:01) &lt;torfri&gt;0  
(12:01) &lt;torfri&gt;agreed  
(12:01) &lt;StephanR&gt;0 postpone  
(12:01) &lt;copierrj&gt;too little time to review PR in detail  
(12:01) &lt;torfri&gt;ok, next TMC meeting  
(12:02) &lt;copierrj&gt;26th of March 11:00h  
(12:02) &lt;stenger&gt;+1  
(12:02) &lt;StephanR&gt;+1  
(12:02) &lt;copierrj&gt;+1  
(12:02) &lt;torfri&gt;+1  
(12:02) &lt;torfri&gt;Shall we prepare a release 3.4.16?  
(12:02) &lt;copierrj&gt;+1  
(12:02) &lt;StephanR&gt;+1  
(12:02) &lt;torfri&gt;+1  
(12:02) &lt;stenger&gt;+1  
(12:03) &lt;copierrj&gt;bye  
(12:03) &lt;StephanR&gt;bye  
