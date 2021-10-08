# TMC Meeting Minutes 2021-10-08


(11:00) &lt;tfr42&gt;Hi  
(11:01) &lt;StephanR&gt;Hi  
(11:01) &lt;stenger&gt;Hi  
(11:02) &lt;StephanR&gt;https://meet.google.com/sdn-hvdf-kof  
(11:03) &lt;copierrj&gt;i  
(11:03) &lt;copierrj&gt;hi  
(11:03) &lt;StephanR&gt;Hi  
(11:03) &lt;stenger&gt;https://meet.google.com/sdn-hvdf-kof  
(11:03) &lt;StephanR&gt;https://meet.google.com/sdn-hvdf-kof  
(11:04) &lt;StephanR&gt;Log of last TMC Meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20210924  
(11:07) &lt;tfr42&gt;What#s on our agenda for today?  
(11:08) &lt;tfr42&gt;Current status of the build and integration tests  
(11:09) &lt;tfr42&gt;The commit on master to fix the handbook build - https://github.com/deegree/deegree3/commit/067447dc3e8f4a1e97ec00e1700730beba424d7d  
(11:09) &lt;tfr42&gt;Feedback from FOSS4G 2021 conf  
(11:10) &lt;tfr42&gt;We have 4 open issues in https://github.com/deegree/infrastructure/issues  
(11:13) &lt;tfr42&gt;https://github.com/deegree/infrastructure/issues/23 is still open  
(11:13) &lt;tfr42&gt;https://github.com/deegree/infrastructure/issues/24 is still open  
(11:19) &lt;tfr42&gt;outdated files have been removed from the workspace, but this didn't resolve the failing integration tests for WMS/WMTS  
(11:20) &lt;StephanR&gt;With regard to the different integration tests and different results localy/ on server.  
(11:21) &lt;StephanR&gt;Tomcat with Ubuntu for example, uses Eclipse Temurin as OpenJDK in their Image https://github.com/docker-library/tomcat/blob/master/9.0/jdk8/temurin-focal/Dockerfile  
(11:29) &lt;tfr42&gt;the cleanup of the workspace for the utah-demo is documented in https://github.com/deegree/infrastructure/issues/24  
(11:32) &lt;StephanR&gt;For example this Integration Test has logging of results to the logs https://github.com/deegree/deegree3/blob/master/deegree-tests/deegree-wms-similarity-tests/src/test/java/org/deegree/services/wms/WMSSimilarityIntegrationTest.java  
(11:37) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1210   
(11:38) &lt;tfr42&gt;issue describes the changes needed to the integration tests using image comparision  
(11:39) &lt;tfr42&gt;Can we keep the commit on master: https://github.com/deegree/deegree3/commit/067447dc3e8f4a1e97ec00e1700730beba424d7d ?  
(11:39) &lt;copierrj&gt;+1  
(11:39) &lt;tfr42&gt;+1  
(11:39) &lt;StephanR&gt;+1  
(11:40) &lt;tfr42&gt;Ok thanks  
(11:40) &lt;tfr42&gt;short feedback from FOSS4G 2021  
(11:46) &lt;tfr42&gt;two talks were given about deegree   
(11:46) &lt;tfr42&gt;1st was about "How to contribute to deegree"   
(11:47) &lt;tfr42&gt;2nd  was about "Current state of deegree in 2021"  
(11:47) &lt;tfr42&gt;Couple of questions have been asked   
(11:48) &lt;tfr42&gt;One question was about our support for alternatives for docker since docker enterprise requires licenses   
(11:50) &lt;tfr42&gt;Video from FOSS4G AGM 2021 is online https://www.youtube.com/watch?v=daXH-fcvrOg  
(11:50) &lt;tfr42&gt;slides about deegree are about minute 39,35s  
(11:55) &lt;tfr42&gt;During the AGM it was mentioned that all OSGeo projects shall apply for their money   
(11:59) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/deegree-budget-2021  
(12:02) &lt;tfr42&gt;The idea is to apply for the money for a code sprint during a face2face meeting  
(12:06) &lt;tfr42&gt;We plan to arrange a meeting beginning of next year  
(12:10) &lt;tfr42&gt;Next meeting 22nd of Oct  
(12:10) &lt;tfr42&gt;11-12 CET  
(12:10) &lt;stenger&gt;+1  
(12:10) &lt;copierrj&gt;+1  
(12:10) &lt;StephanR&gt;+1  
(12:14) &lt;tfr42&gt;Talk to you in 2 weeks  
(12:14) &lt;StephanR&gt;bye  
(12:14) &lt;tfr42&gt;bye  
(12:15) &lt;stenger&gt;bye  
