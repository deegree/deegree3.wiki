# TMC Meeting Minutes 2020-10-02

(11:01) &lt;tfr42&gt;hi  
(11:01) &lt;StephanR&gt;Hi  
(11:03) - Florian4 joined  
(11:04) &lt;tfr42&gt;Hi  
(11:04) &lt;tfr42&gt;let's start  
(11:04) &lt;tfr42&gt;what is on our agenda?  
(11:04) &lt;Florian4&gt;Hello  
(11:05) &lt;Florian4&gt;I just wanted to see whats currently happening in the deegree community  
(11:05) &lt;StephanR&gt;Video-Call for this Meeting https://meet.google.com/bqx-jxjn-zih  
(11:07) &lt;tfr42&gt;Open tasks from last meeting regarding build server and jobs building deegre  
(11:08) &lt;copierrj&gt;What about support for GML 3.2.2?  
(11:08) &lt;StephanR&gt;Chat-Log for the last meeting is now online https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20200925  
(11:09) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/974  
(11:10) &lt;tfr42&gt;for improving GML 3.2.1 support  
(11:11) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1088 issue about support 3.2.2  
(11:13) &lt;tfr42&gt;in http://schemas.opengis.net/gml/ReadMe.txt I can't find a version 3.3.2  
(11:15) &lt;copierrj&gt;pull requests  
(11:16) &lt;tfr42&gt;anything else?  
(11:16) &lt;tfr42&gt;If not, then let's start with the BuildServer and related issues  
(11:17) &lt;tfr42&gt;http://buildserver.deegree.org/job/deegree3.4-pipeline/  
(11:18) &lt;tfr42&gt;is building master branch using the Jenkinsfile with most recent version JDK  
(11:18) &lt;tfr42&gt;and upgraded all OpenJDK based JRE https://github.com/deegree/deegree3/issues/1074  
(11:21) &lt;tfr42&gt;https://github.com/deegree/deegree3/blob/6cf660f982baa4f24fb77f4902858114d8a715a8/Jenkinsfile#L9  
(11:22) - Florian4 quit (Remote host closed the connection)  
(11:27) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1087  
(11:27) &lt;copierrj&gt;also failed because GC limit  
(11:34) &lt;tfr42&gt;increase memory 2Gb for the build job  
(11:40) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/Infrastructure  
(11:43) &lt;tfr42&gt;www.deegree.org Hetzner EX41 136.243.175.5, a01:4f8:171:2404::/64 Server für deegree-Projekt  
(11:48) - tfr42 quit (Read error: Connection reset by peer)  
(11:48) - tfr42 joined  
(11:51) &lt;tfr42&gt;sudo systemctl start tomcat_hudson  
(11:51) &lt;tfr42&gt;to restart jenkins  
(11:53) &lt;StephanR&gt;enabled the default startup for the tomcats demo, hudson, nexus, ogcri  
(11:54) &lt;tfr42&gt;the classic job has been restarted http://buildserver.deegree.org/job/deegree-3.4-master/231/  
(11:54) &lt;tfr42&gt;with 2 GB of RAM  
(11:54) &lt;tfr42&gt;I will change the values for the pipeline too  
(11:56) &lt;copierrj&gt;fingers crossed  
(11:57) &lt;tfr42&gt;the Jenkinsfile has been updated as well  
(12:00) - torfri joined  
(12:02) - tfr42 quit (Ping timeout: 240 seconds)  
(12:02) &lt;torfri&gt;regarding the mailing list for TMC I will ask Jens  
(12:04) &lt;copierrj&gt;next meeting?  
(12:04) &lt;copierrj&gt;16h of october  
(12:04) &lt;stenger&gt;+1  
(12:04) &lt;StephanR&gt;+1  
(12:04) &lt;torfri&gt;+1  
(12:04) &lt;copierrj&gt;11:00h-12:00h  
(12:08) &lt;copierrj&gt;bye  