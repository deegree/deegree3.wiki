# TMC Meeting Minutes 2021-01-29

(10:59) &lt;stenger&gt;Hi  
(11:00) &lt;StephanR&gt;Hi  
(11:00) &lt;StephanR&gt;https://meet.google.com/wky-gabq-xqe  
(11:01) - copierrj joined  
(11:01) &lt;copierrj&gt;hi  
(11:01) &lt;StephanR&gt;https://meet.google.com/wky-gabq-xqe  
(11:01) &lt;StephanR&gt;Hi  
(11:03) &lt;torfri&gt;hello  
(11:03) &lt;torfri&gt;hello  
(11:04) &lt;StephanR&gt;Hi  
(11:04) &lt;StephanR&gt;https://meet.google.com/wky-gabq-xqe  
(11:04) &lt;torfri&gt;hello  
(11:06) &lt;StephanR&gt;Agenda ?  
(11:06) &lt;StephanR&gt;Pull-Requests  
(11:06) &lt;StephanR&gt;Temporary Build-Server VM  
(11:06) &lt;torfri&gt;Any other topics?  
(11:07) &lt;stenger&gt;CITE tests  
(11:07) &lt;torfri&gt;#1120 Preparing next major version (3.5 aka 4.0)  
(11:07) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1101  
(11:08) &lt;torfri&gt;#1116 Using cla-bot for checking if contributor have signed the CLA  
(11:08) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1022  
(11:08) &lt;torfri&gt;#1113 Replace xml-matchers with XMLUnit TMC discussion  contributions welcome  enhancement  
(11:08) &lt;torfri&gt;#1103 Upgrade to gdal 3.x  
(11:08) &lt;torfri&gt;#1109 Decommission of deegree's build in OpenLayer v2 client  
(11:09) &lt;torfri&gt;and finally the OSGeo/Apache/OGC Code Sprint  
(11:10) &lt;torfri&gt;Any thing else?  
(11:10) &lt;torfri&gt;Ok, let's start with the build server VM  
(11:10) &lt;torfri&gt;currently it is still in use  
(11:12) &lt;StephanR&gt;http://buildserver.deegree.org/computer/(master)/builds  
(11:12) &lt;StephanR&gt;This one has jobs in the build history  
(11:12) &lt;StephanR&gt;http://buildserver.deegree.org/computer/Temp.Buildbot/builds has no builds in history  
(11:13) &lt;torfri&gt;history may be incomplete, check https://buildserver.deegree.org/view/Failing%20Jobs/job/deegree-3.4/job/pull-request/job/PR-1041/55/console and Running on Temp.Buildbot in /home/jenkins/workspace/deegree-3.4_pull-request_PR-1041  
(11:18) &lt;torfri&gt;Current status is that the build bot is still required to build PR with Jenkins  
(11:18) &lt;torfri&gt;The following issues are not resolved:  
(11:19) &lt;torfri&gt;1. The "no space left on device" error on the build bot due to messed up build with the deegree maven plugin  
(11:20) &lt;torfri&gt;2. The master node lacks of RAM and can not execute the build jobs  
(11:22) &lt;torfri&gt;3. the deegree maven plugin generates exponential growing temporary files in maven local cache  
(11:24) &lt;torfri&gt;Possibel approaches to mitigate the mentioned issues:  
(11:25) &lt;torfri&gt;regarding 3 "deegree maven plugin" is to disable it  
(11:27) &lt;torfri&gt;regarding 2 "master node is under powered and lacks RAM" is to migrate it to a new virtual cloud server, asking FOSSGIS for funding of a new machine  
(11:27) &lt;torfri&gt;and disabling services which are not required anymore such as the demos  
(11:28) &lt;torfri&gt;regarding 1 see proposal for 3  
(11:30) &lt;torfri&gt;see https://github.com/deegree/deegree3/issues/1072  
(11:30) &lt;StephanR&gt;As discussed, it is still planned to shut down the temporary build VM in a timely manner.  
(11:30) &lt;StephanR&gt;Currently, the sponsorship will be extended for another month (end of February).  
(11:34) &lt;torfri&gt;https://www.fossgis.de/wiki/IT-Technik  
(11:35) &lt;torfri&gt;Hetzner EX41  
(11:35) &lt;torfri&gt;What is best upgrade for that machine?  
(11:36) &lt;torfri&gt;currently 46,41 €/month  
(11:39) &lt;torfri&gt;I will get in contact with FOSSGIS  
(11:39) &lt;torfri&gt;Then next topic - Code Sprint  
(11:40) &lt;torfri&gt;https://github.com/opengeospatial/joint-ogc-osgeo-asf-sprint-2021  
(11:42) &lt;torfri&gt;https://github.com/opengeospatial/joint-ogc-osgeo-asf-sprint-2021/blob/master/implementations.adoc  
(11:46) &lt;torfri&gt;Everone is invited to join. The TMC will not register the deegree project. But again every individual is invited to do so and to participate.  
(11:47) &lt;torfri&gt;+1  
(11:47) &lt;StephanR&gt;+1  
(11:47) &lt;copierrj&gt;+1  
(11:47) &lt;stenger&gt;+1  
(11:48) &lt;torfri&gt;for the last 10 minutes PR  
(11:48) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1101  
(11:49) &lt;copierrj&gt;+1  
(11:49) &lt;stenger&gt;+1  
(11:49) &lt;StephanR&gt;+1  
(11:49) &lt;torfri&gt;+1  
(11:50) &lt;StephanR&gt;merged  
(11:50) &lt;torfri&gt;https://github.com/deegree/deegree3/pull/1097  
(11:56) &lt;torfri&gt;what about to merge it today and provide a full fix with a new PR in the future  
(11:57) &lt;copierrj&gt;i've added a reference to this PR in https://github.com/deegree/deegree3/pull/1099  
(11:58) &lt;torfri&gt;+1  
(11:58) &lt;copierrj&gt;+1  
(11:58) &lt;StephanR&gt;0  
(11:58) &lt;stenger&gt;+1  
(11:58) &lt;StephanR&gt;merged  
(11:59) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1022  
(12:05) &lt;torfri&gt;0 let's postpone  
(12:08) &lt;StephanR&gt;postpone for this meeting  
(12:09) &lt;copierrj&gt;agreed, let's bundle this change with other breaking changes  
(12:09) &lt;torfri&gt;issue https://github.com/deegree/deegree3/issues/1120 version 4.0/3.5 will be discussed next meeting  
(12:12) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/953  
(12:13) - stenger quit (Quit: Ping timeout (120 seconds))  
(12:13) - copierrj quit (Quit: Ping timeout (120 seconds))  
(12:14) - copierrj joined  
(12:15) &lt;torfri&gt;next meeting  
(12:15) &lt;copierrj&gt;12th of Feb  
(12:15) &lt;torfri&gt;2021-02-12 11-12 CET  
(12:15) &lt;copierrj&gt;+1  
(12:15) &lt;StephanR&gt;+1  
(12:16) - stenger joined  
(12:16) &lt;torfri&gt;minor release will be prepared 3.4.15  
(12:16) &lt;copierrj&gt;+1  
(12:16) &lt;StephanR&gt;+1  
(12:16) &lt;stenger&gt;+1  
(12:17) &lt;copierrj&gt;bye  
(12:17) - copierrj quit (Client Quit)  
