# TMC Meeting Minutes 2022-10-19

(17:02) &lt;copierrj&gt;hi  
(17:02) &lt;tfr42[m]&gt;Hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/fmu-imtg-vni  
(17:06) &lt;tfr42[m]&gt;The chat log from last meeting is not the right one, and will be updated ....  
(17:06) &lt;StephanR&gt;The chatlogs are now the correct one https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20221005  
(17:07) &lt;tfr42[m]&gt;thanks  
(17:07) &lt;tfr42[m]&gt;Open tasks from last meeting:  
(17:08) &lt;tfr42[m]&gt;- building release version 3.4.33  
(17:08) &lt;StephanR&gt;- dependabot alert for jettison (now has a pr)  
(17:08) &lt;tfr42[m]&gt;The release was blocked due to build issues, see https://buildserver.deegree.org/view/Failing%20Jobs/job/deegree-3.4/job/deegree-3.4-master/328/console  
(17:10) &lt;stenger&gt;Question about GDAL  
(17:10) &lt;tfr42[m]&gt;Requests for enhancements:  
(17:10) &lt;tfr42[m]&gt;https://github.com/deegree/deegree3/issues/1393  
(17:10) &lt;tfr42[m]&gt;https://github.com/deegree/deegree3/issues/1394  
(17:11) &lt;StephanR&gt;- pull requests (deegree3)  
(17:11) &lt;StephanR&gt;- pull request (infrastructure)  
(17:14) &lt;tfr42[m]&gt;Ok, then let's start with the the open task from last meeting, building release v.3.4.33  
(17:15) &lt;tfr42[m]&gt;This page explains why https://plugins.jenkins.io/maven-plugin/#plugin-content-risks  
(17:34) &lt;tfr42[m]&gt;Ok, we will use the pipeline build job type using the pipeline to call maven release plugin   
(17:34) &lt;tfr42[m]&gt;The version tag shall be passed as a variable  
(17:34) &lt;copierrj&gt;+1  
(17:35) &lt;tfr42[m]&gt;the jobs for building with JDK 1.8 corretto and adoptopenjdk shall be removed  
(17:35) &lt;copierrj&gt;+1  
(17:35) &lt;tfr42[m]&gt;+1  
(17:35) &lt;StephanR&gt;+1 (and also to adopt this for 3.5 line as well)  
(17:37) &lt;tfr42[m]&gt;I will prepare a PR for this. Creating the PR from a new branch in the main repository.  
(17:37) &lt;StephanR&gt;cool, thanks  
(17:38) &lt;tfr42[m]&gt;security depbot updates  
(17:38) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1413  
(17:41) &lt;copierrj&gt;+1  
(17:41) &lt;StephanR&gt;+1  
(17:41) &lt;stenger&gt;+1  
(17:41) &lt;tfr42[m]&gt;+1 (for merging)  
(17:41) &lt;copierrj&gt;merged  
(17:41) &lt;StephanR&gt;and i will a pr for next meeting which tries to removes jettison  
(17:57) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1412  
(18:01) &lt;stenger&gt;New issue for GDAL: https://github.com/deegree/deegree3/issues/1415  
(18:04) &lt;copierrj&gt;+1  
(18:06) &lt;StephanR&gt;+1  
(18:11) &lt;tfr42[m]&gt;+1  
(18:11) &lt;stenger&gt;+1  
(18:12) &lt;copierrj&gt;merged  
(18:12) &lt;tfr42[m]&gt;Next meeting?  
(18:12) &lt;copierrj&gt;2nd of november?  
(18:13) &lt;copierrj&gt;17:00 CET  
(18:13) &lt;tfr42[m]&gt;+1  
(18:13) &lt;StephanR&gt;+1  
(18:13) &lt;stenger&gt;+1  
(18:14) &lt;copierrj&gt;+1  
(18:15) &lt;stenger&gt;Bye  
(18:15) &lt;StephanR&gt;bye  
(18:15) &lt;copierrj&gt;bye  
