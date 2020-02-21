# TMC Meeting Minutes 2020-02-21

(11:04) &lt;copierrj&gt;hi  
(11:05) &lt;dstenger&gt;Hi  
(11:05) &lt;StephanR&gt;Hi  
(11:05) &lt;dstenger&gt;Voice channel for today: https://hangouts.google.com/call/poK33l_UD9nVDiN3nB7dAEEI  
(11:05) &lt;tfr42&gt;Ok, what is on our agenda for today?  
(11:06) &lt;copierrj&gt;CI setup  
(11:07) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1034  
(11:07) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/1033  
(11:07) &lt;dstenger&gt;Current status of master branch  
(11:09) &lt;tfr42&gt;Bug or question  - https://github.com/deegree/deegree3/issues/1030 ?  
(11:12) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1034  
(11:12) &lt;tfr42&gt;Ok, let's start with PR #1034  
(11:25) &lt;tfr42&gt;Currently Jenkins is build every Pull Request with this Job: http://buildserver.deegree.org/job/deegree%20PR/  
(11:28) &lt;tfr42&gt;The build currently uses Oracle JDK 8 as in https://github.com/deegree/deegree3/blob/master/Jenkinsfile defined  
(11:30) &lt;tfr42&gt;Build jobs with OpenJDK 8  - http://buildserver.deegree.org/view/misc/job/deegree-3.4-openjdk8/  
(11:31) &lt;tfr42&gt;and with Amazon Corretto - http://buildserver.deegree.org/view/misc/job/deegree-3.4-Corretto8/  
(11:33) &lt;tfr42&gt;The OpenJDK 8 build is using https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.3%2B7/OpenJDK11U-jdk_x64_linux_hotspot_11.0.3_7.tar.gz  
(11:33) &lt;tfr42&gt;Update to 11.0.6  
(11:34) &lt;tfr42&gt;sorry, wrong linkk  
(11:34) &lt;tfr42&gt;https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u232-b09/OpenJDK8U-jdk_x64_linux_hotspot_8u232b09.tar.gz  
(11:36) &lt;tfr42&gt;Ok, first try is to switch the multi branch job from Oracle JDK 8 to Adopt Open JDK 8  
(11:36) &lt;copierrj&gt;+1  
(11:36) &lt;StephanR&gt;+1  
(11:40) &lt;tfr42&gt;Currently we have "oracle-jdk8" as tool string  
(11:41) &lt;tfr42&gt;for OpenJDK 8 I do propose "adoptopenjdk-jdk8"  
(11:41) &lt;StephanR&gt;and also corretto-jdk8  
(11:41) &lt;copierrj&gt;+1  
(11:41) &lt;StephanR&gt;+1  
(11:42) &lt;tfr42&gt;And "mvn-3.6" instead of "Maven 3.6.3"  
(11:42) &lt;copierrj&gt;+1  
(11:42) &lt;StephanR&gt;+1  
(11:43) &lt;tfr42&gt;ok, then "maven-3.6"  
(11:43) &lt;copierrj&gt;+2  
(11:43) &lt;StephanR&gt;+1  
(11:44) &lt;tfr42&gt;I will do the changes to Jenkinsfile and Jenkins setup and pull the changes directly to master  
(11:44) &lt;tfr42&gt;OK?  
(11:44) &lt;copierrj&gt;+1  
(11:44) &lt;StephanR&gt;+1  
(11:51) &lt;copierrj&gt;We are going to fix Jenkins. After we manage to do that we drop Travis.  
(11:52) &lt;tfr42&gt;+1  
(11:52) &lt;StephanR&gt;+1  
(11:53) &lt;copierrj&gt;I'll replicate the Jenkins pipeline in a multi-stage docker build  
(11:54) &lt;tfr42&gt;Ok, I will prepare Jenkins on plaza  
(11:57) &lt;tfr42&gt;Currently Jenkins runs with 1.8.0_171-8u171-b11-1~bpo8+1-b11  
(12:04) &lt;tfr42&gt;http://buildserver.deegree.org/view/Pull%20Requests/job/deegree%20PR/  
(12:05) &lt;tfr42&gt;http://buildserver.deegree.org/view/Pull%20Requests/job/deegree%20PR/job/master/  
(12:12) &lt;copierrj&gt;next meeting 6th of March?  
(12:12) &lt;tfr42&gt;+1  
(12:12) &lt;StephanR&gt;+1  
(12:12) &lt;dstenger&gt;+1  
(12:12) &lt;copierrj&gt;11:00h - 12:00h  