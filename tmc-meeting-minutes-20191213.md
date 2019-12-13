# TMC Meeting Minutes 2019-12-13

(11:03) &lt;copierrj&gt;hi  
(11:03) &lt;dstenger&gt;Hi  
(11:03) &lt;tfr42&gt;Hi  
(11:03) &lt;StephanR&gt;Hi  
(11:03) &lt;tfr42&gt; please join https://hangouts.google.com/call/iFvatbPPwA9jVPBgYCQHAEEI  
(11:04) &lt;tfr42&gt;Ok, let's start  
(11:04) &lt;copierrj&gt;Agenda?  
(11:04) &lt;tfr42&gt;Release 3.4.11  
(11:04) &lt;tfr42&gt;issues from last time https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20191206  
(11:06) &lt;tfr42&gt;CI - current status of Travis, GitHub and our own Jenkins CI with Jenkinsfile  
(11:06) &lt;copierrj&gt;PRs  
(11:08) &lt;tfr42&gt;Status of Schema file handling and preparation for deegree version 3.5  
(11:13) &lt;tfr42&gt;may be we can schedule a hack event at FOSSGIS conference in Freiburg or a meeting at LinuxHotel in Essen  
(11:13) &lt;tfr42&gt;I can check for funding by OSGeo  
(11:14) &lt;copierrj&gt;I'll prepare a doodle for picking a date  
(11:19) &lt;StephanR&gt;Landwehrstraße 143, 59368 Werne  
(11:23) &lt;tfr42&gt;Status of CI  
(11:25) &lt;tfr42&gt;the recent travis ci build didn't discover a dependencies between the PR #1003 and #1004  
(11:28) &lt;tfr42&gt;relates to https://github.com/deegree/deegree3/issues/852  
(11:29) &lt;tfr42&gt;and https://github.com/deegree/deegree3/issues/1018  
(11:29) &lt;copierrj&gt;conclusion: we need to rebuild PRs periodically to ensure that up-to-date CI results are used for the decision making process  
(11:30) &lt;tfr42&gt;http://buildserver.deegree.org/view/misc/job/deegree%20PR/view/change-requests/job/PR-1019/  
(11:31) &lt;StephanR&gt;https://help.github.com/en/actions/automating-your-workflow-with-github-actions/persisting-workflow-data-using-artifacts#uploading-build-and-test-artifacts  
(11:36) &lt;tfr42&gt;http://osgeo-org.1560.x6.nabble.com/GeoServer-CITE-Test-Automation-Request-for-Proposal-td5421752.html  
(11:38) &lt;dstenger&gt;https://github.com/geoserver/geoserver/wiki/GSIP-176/automation_proposal.pdf  
(11:39) &lt;tfr42&gt;status of 3.4.11 release  
(11:40) &lt;tfr42&gt;then I will send the notification to the mailing lists and twitter  
(11:40) &lt;tfr42&gt;saying PR #1004 has been reverted  
(11:40) &lt;tfr42&gt;OK?  
(11:40) &lt;copierrj&gt;+1  
(11:40) &lt;StephanR&gt;+1  
(11:40) &lt;dstenger&gt;+1  
(11:42) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1004 needs to be re-created  
(11:45) &lt;tfr42&gt;some PR  
(11:46) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1019  
(11:51) &lt;tfr42&gt;Used JDK on Jenkins is https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u232-b09/OpenJDK8U-jdk_x64_linux_hotspot_8u232b09.tar.gz  
(11:52) &lt;copierrj&gt;+1  
(11:52) &lt;tfr42&gt;+1  
(11:52) &lt;StephanR&gt;+1  
(11:52) &lt;dstenger&gt;+1  
(11:52) &lt;copierrj&gt;merged  
(11:53) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1007  
(11:53) &lt;StephanR&gt;+1  
(11:54) &lt;dstenger&gt;+1  
(11:55) &lt;tfr42&gt;+1  
(11:55) &lt;copierrj&gt;+1  
(11:55) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/930  
(11:56) &lt;copierrj&gt;+1  
(11:56) &lt;dstenger&gt;+1  
(11:56) &lt;StephanR&gt;+1  
(11:56) &lt;tfr42&gt;+1  
(11:56) &lt;copierrj&gt;merged  
(11:56) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1015  
(11:57) &lt;copierrj&gt;+1  
(11:57) &lt;dstenger&gt;+1  
(11:57) &lt;tfr42&gt;+1  
(11:57) &lt;tfr42&gt;https://github.com/deegree/ogc-schemas  
(11:57) &lt;StephanR&gt;+1  
(11:58) &lt;copierrj&gt;merged  
(12:01) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/857  
(12:01) &lt;tfr42&gt;is related to JDK 11  
(12:05) &lt;tfr42&gt;no release today?  
(12:05) &lt;copierrj&gt;+1  
(12:05) &lt;dstenger&gt;+1  
(12:05) &lt;tfr42&gt;I would propose to build a release next tmc meeting  
(12:06) &lt;tfr42&gt;2020-01-10?  
(12:06) &lt;copierrj&gt;+1  
(12:06) &lt;tfr42&gt;+1  
(12:06) &lt;dstenger&gt;+1  
(12:06) &lt;StephanR&gt;+1  
(12:07) &lt;copierrj&gt;bye  
(12:07) - dstenger quit (Remote host closed the connection)  
