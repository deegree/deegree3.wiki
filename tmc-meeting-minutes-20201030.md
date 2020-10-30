# TMC Meeting Minutes 2020-10-30

(11:00) &lt;stenger&gt;Hi  
(11:01) &lt;torfri&gt;Hi  
(11:01) - copierrj joined  
(11:01) &lt;copierrj&gt;hi  
(11:03) &lt;copierrj&gt;?  
(11:03) &lt;torfri&gt;Do we have a voice channel for today?  
(11:03) - lyng joined  
(11:04) &lt;copierrj&gt;torfri not yet I guess  
(11:04) &lt;copierrj&gt;https://meet.google.com/sbb-zqrx-iye  
(11:06) &lt;torfri&gt;Ok, what is on our agenda for today  
(11:06) &lt;torfri&gt;Ok, what is on our agenda for today?  
(11:07) &lt;copierrj&gt;jenkins  
(11:07) &lt;torfri&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20201016  
(11:08) &lt;copierrj&gt;(important)  PRs  
(11:08) &lt;torfri&gt;Blocking issue is the failing build on Jenkins. So most important is to get unstuck asap.  
(11:49) &lt;StephanR&gt;root@plaza ~ # ssh -i temp_buildbot.private.pem jenkins@95.217.223.254  
(11:50) &lt;copierrj&gt;thx  
(11:50) &lt;StephanR&gt;np  
(12:10) &lt;torfri&gt;Build pipeline job http://buildserver.deegree.org/job/deegree3.4-pipeline/ is running on the testing bot  
(12:11) &lt;torfri&gt;git has been installed  
(12:11) &lt;torfri&gt;currently the jobs fails due to the following error:  
(12:11) &lt;torfri&gt;java.lang.NullPointerException  
(12:11) &lt;torfri&gt; at org.deegree.rendering.r2d.Java2DRendererTest.testTextStyling(Java2DRendererTest.java:511)  
(12:14) &lt;torfri&gt;For today we can summarize that the build infrastructure has extended with an additional jenkins build bot  
(12:14) &lt;torfri&gt;The pipeline job can be executed on that new build bot  
(12:14) &lt;torfri&gt;but it fails due to a NPE in the Java2DRendererTest.java  
(12:15) &lt;torfri&gt;This needs further investigations  
(12:15) &lt;torfri&gt;Any volunteers to dive into the issue?  
(12:18) &lt;torfri&gt;I can have a look into it  
(12:18) &lt;torfri&gt;But I can't promise sucess :-(  
(12:19) &lt;torfri&gt;Next week additional meeting regarding CI issues next Friday 11-12  
(12:20) &lt;copierrj&gt;+1  
(12:20) &lt;torfri&gt;Regular TMC meeting Friday in two weeks 11-12  
(12:20) &lt;stenger&gt;+1  
(12:20) &lt;torfri&gt;Ok, Friday 2020-11-13 11-12 next TMC meeting  
(12:21) &lt;copierrj&gt;+1  
(12:21) &lt;torfri&gt;Thanks and keep fingers crossed  
(12:21) &lt;copierrj&gt;bye  
(12:22) &lt;torfri&gt;bye  
(12:22) &lt;stenger&gt;bye  