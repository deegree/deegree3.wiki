# TMC Meeting Minutes 2021-11-03

(18:01) &lt;copierrj&gt;hi  
(18:01) &lt;stenger&gt;Hi  
(18:01) &lt;StephanR&gt;Hi  
(18:02) &lt;StephanR&gt;https://meet.google.com/ocr-togx-ymv  
(18:04) &lt;tfr42_&gt;Hi  
(18:04) &lt;copierrj&gt;https://meet.google.com/ocr-togx-ymv  
(18:07) &lt;tfr42_&gt;What's on the agenda for today?  
(18:07) &lt;tfr42_&gt;Current status of preparing next release version  
(18:08) &lt;tfr42_&gt;https://buildserver.deegree.org/job/deegree-3.4-master/273/ is back stable  
(18:11) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1168  
(18:12) &lt;tfr42_&gt;The PR https://github.com/deegree/deegree3/pull/1168 should got into the next release  
(18:13) &lt;stenger&gt;Review of new GmlTool: https://github.com/deegree/deegree3/issues/1222  
(18:13) &lt;stenger&gt;Add data to utah workspace: https://github.com/deegree/deegree3/pull/1213  
(18:14) &lt;stenger&gt;Configure JDBC connection of deegree-workspace-csw: https://github.com/deegree/deegree3/pull/1214  
(18:14) &lt;stenger&gt;https://github.com/deegree/deegree-workspaces/pulls  
(18:17) &lt;tfr42_&gt;https://github.com/lat-lon/deegree-gmltool/blob/init-7694/pom.xml  
(18:23) &lt;tfr42_&gt;The issue about dropping the deegree-spring module: https://github.com/deegree/deegree3/issues/1217  
(18:35) &lt;tfr42_&gt;The build is back green for https://buildserver.deegree.org/view/Failing%20Jobs/job/deegree-3.4/job/pull-request/job/PR-1168/11/console  
(18:39) &lt;StephanR&gt;We talked about the removal of spring and voted with +4 (https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20211022)  
(18:43) &lt;stenger&gt;Motion: Content of #1222 is migrated into deegree3 repository.  
(18:45) &lt;copierrj&gt;clearification: this is going to replace some tools within the already existing deegree-tools module  
(18:46) &lt;copierrj&gt;module deegree-tools-config  
(18:47) &lt;tfr42_&gt;+1  
(18:47) &lt;copierrj&gt;+1  
(18:47) &lt;stenger&gt;+1  
(18:47) &lt;StephanR&gt;+1  
(18:48) &lt;StephanR&gt;https://repo.deegree.org/#browse/search/maven=attributes.maven2.groupId%3Dorg.deegree%20AND%20attributes.maven2.artifactId%3Ddeegree-workspace-utah  
(18:48) &lt;StephanR&gt;3.4.16 -&gt; extension: deegree-workspace  
(18:48) &lt;StephanR&gt;3.4.17 -&gt; jar  
(18:48) &lt;StephanR&gt;3.4.18 -&gt; zip  
(18:50) &lt;StephanR&gt;Proposal extend of the workaround to redirect in dependency to the verions  
(18:50) &lt;StephanR&gt;related code is here: https://github.com/deegree/infrastructure/blob/main/docker/nexus-redirect/app.go#L25-L30  
(18:51) &lt;copierrj&gt;+1  
(18:51) &lt;stenger&gt;+1  
(18:52) &lt;tfr42_&gt;+1  
(18:52) &lt;StephanR&gt;+1  
(18:53) &lt;StephanR&gt;I will prepare a pull request for the next tmc meeting  
(18:53) &lt;tfr42_&gt;thans  
(18:53) &lt;tfr42_&gt;thanks  
(18:55) &lt;tfr42_&gt;PR is OK and ready to merge: https://github.com/deegree/deegree3/pull/1168    
(18:55) &lt;StephanR&gt;+1  
(18:55) &lt;copierrj&gt;+1  
(18:55) &lt;tfr42_&gt;+1  
(18:55) &lt;stenger&gt;+1  
(18:56) &lt;StephanR&gt;merged  
(19:05) &lt;tfr42_&gt;My proposal is to upgrade Maven and OpenJDK for Jenkins CI   
(19:05) &lt;tfr42_&gt;https://maven.apache.org/docs/3.8.3/release-notes.html  
(19:05) &lt;tfr42_&gt;https://projects.eclipse.org/projects/adoptium  
(19:05) &lt;copierrj&gt;https://blog.adoptopenjdk.net/2021/08/goodbye-adoptopenjdk-hello-adoptium/  
(19:06) &lt;tfr42_&gt;https://adoptopenjdk.net/ is not longer maintained and the successor is https://adoptium.net/?variant=openjdk11  
(19:07) &lt;copierrj&gt;let's upgrade to adoptium  
(19:08) &lt;StephanR&gt;+1 Adoption=Eclipse Temurin  
(19:08) &lt;tfr42_&gt;+1  
(19:08) &lt;copierrj&gt;+1  
(19:08) &lt;tfr42_&gt;Next meeting in 2 weeks  
(19:09) &lt;copierrj&gt;17th of november  
(19:09) &lt;copierrj&gt;18:00h - 19:00 CET  
(19:09) &lt;tfr42_&gt;+1  
(19:09) &lt;copierrj&gt;+1  
(19:09) &lt;StephanR&gt;+1  
(19:09) &lt;stenger&gt;+1  
(19:10) &lt;copierrj&gt;bye  
