# TMC Infrastructure Meeting Minutes 2021-06-11

(11:01) - copierrj joined  
(11:01) &lt;copierrj&gt;hi  
(11:02) - SR81 joined  
(11:02) - SR81 quit (Client Quit)  
(11:03) &lt;StephanR&gt;Hi  
(11:03) - tfr42 joined  
(11:04) &lt;StephanR&gt;https://meet.google.com/tmk-kfkt-dke  
(11:04) - stenger joined  
(11:04) &lt;stenger&gt;Hi  
(11:04) &lt;StephanR&gt;Hi  
(11:04) &lt;StephanR&gt;https://meet.google.com/tmk-kfkt-dke  
(11:04) &lt;stenger&gt;Hi  
(11:08) &lt;tfr42&gt;What's on our agenda for today?  
(11:09) &lt;tfr42&gt;Changes at freenode https://github.com/deegree/deegree3/issues/1149  
(11:09) &lt;StephanR&gt;- Infrastructure Remove old Nexus https://github.com/deegree/infrastructure/pull/20  
(11:09) &lt;StephanR&gt;- Infrastructure automated upgrade  
(11:11) &lt;tfr42&gt;Stuck build due to failing integration tests https://buildserver.deegree.org/job/deegree-3.4-openjdk8/lastCompletedBuild/testReport/  
(11:12) - Gast joined  
(11:12) &lt;stenger&gt;- Publish deegree CITE workspace for reference implementations on deegree infrastructure?  
(11:13) &lt;tfr42&gt;Do we have an issue for this activity?  
(11:14) &lt;StephanR&gt;central reports this for the open updates:  
(11:14) &lt;StephanR&gt;77 updates can be installed immediately.  
(11:14) &lt;StephanR&gt;31 of these updates are security updates.  
(11:15) &lt;tfr42&gt;Ok, that's shall it for now  
(11:15) &lt;tfr42&gt;Let's start with the infrastructure  
(11:15) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/20/files  
(11:15) &lt;stenger&gt;Issue for CITE workspace: https://github.com/deegree/deegree3/issues/1150  
(11:16) - Gast quit (Client Quit)  
(11:24) &lt;StephanR&gt;+1  
(11:24) &lt;tfr42&gt;+1  
(11:24) &lt;stenger&gt;+1  
(11:24) &lt;copierrj&gt;+1  
(11:24) &lt;tfr42&gt;merged  
(11:25) &lt;tfr42&gt;Next topic "Publish deegree CITE workspace to deegree organisation"  
(11:27) &lt;tfr42&gt;What's needs to be done?  
(11:27) &lt;tfr42&gt;Add a new repo under the deegree organisation https://github.com/deegree/  
(11:28) - Unknown command (dev/md2)  
(11:28) &lt;StephanR&gt;# /dev/md2        2.0T  1.8T   53G  98% /  
(11:28) &lt;StephanR&gt;# /dev/md3        1.7T  529M  1.6T   1% /home  
(11:29) &lt;StephanR&gt;The infrastructure has been updated docker-compose up --remove-orphans -d  
(11:36) &lt;tfr42&gt;println "ls -1 /var/jenkins_home/jobs/deegree-3.4/jobs/pull-request/branches".execute().text  
(11:38) &lt;tfr42&gt;we shall enable the housekeeping skript which we used to cleanup the bot  
(11:38) &lt;tfr42&gt;https://buildserver.deegree.org/view/misc/job/internal/job/wipeout_workspace_directories/ needs an adjustment of the build folder of the pull requests  
(11:39) &lt;copierrj&gt;+1  
(11:39) &lt;stenger&gt;+1  
(11:39) &lt;StephanR&gt;+1  
(11:39) &lt;tfr42&gt;I can offer to fix the job and to adjust the path so all target folders are removed  
(11:40) &lt;copierrj&gt;thx  
(11:40) &lt;tfr42&gt;coming back to the topic "Publish deegree CITE workspace to deegree organisation"  
(11:41) &lt;tfr42&gt;we need a repo  
(11:41) &lt;tfr42&gt;and a name  
(11:41) &lt;tfr42&gt;a build job to deploy the artifact  
(11:45) &lt;StephanR&gt;RUN mv /usr/local/tomcat/webapps/deegree-webservices.war \  
(11:45) &lt;StephanR&gt;                /usr/local/tomcat/webapps/deegree-webservices-${OGCRI_VERSION}.war \  
(11:45) &lt;StephanR&gt;        && echo "Prepare empty ROOT" \  
(11:45) &lt;StephanR&gt;        && ( test -d /usr/local/tomcat/webapps/ROOT || mkdir /usr/local/tomcat/webapps/ROOT ) \  
(11:45) &lt;StephanR&gt;        && rm -rf /usr/local/tomcat/webapps/ROOT \  
(11:45) &lt;StephanR&gt;        && mkdir /usr/local/tomcat/webapps/ROOT \  
(11:45) &lt;StephanR&gt;        && echo "Done"  
(11:45) &lt;StephanR&gt;ADD ogcri /root/.deegree  
(11:50) &lt;StephanR&gt;Workspaces used for the demo instance  
(11:50) &lt;StephanR&gt;deegree-workspace-csw  
(11:50) &lt;StephanR&gt;deegree-workspace-inspire  
(11:50) &lt;StephanR&gt;deegree-workspace-utah  
(11:50) &lt;StephanR&gt;deegree-workspace-wps  
(11:51) &lt;tfr42&gt;&lt;dependency&gt;  
(11:51) &lt;tfr42&gt;      &lt;groupId&gt;org.deegree&lt;/groupId&gt;  
(11:51) &lt;tfr42&gt;      &lt;artifactId&gt;utah-demodata&lt;/artifactId&gt;  
(11:51) &lt;tfr42&gt;      &lt;version&gt;3.2&lt;/version&gt;  
(11:51) &lt;tfr42&gt;      &lt;type&gt;zip&lt;/type&gt;  
(11:51) &lt;tfr42&gt;    &lt;/dependency&gt;  
(11:53) &lt;tfr42&gt;Path    org/deegree/utah-demodata/3.2/utah-demodata-3.2.zip  
(11:53) &lt;tfr42&gt;Content type    application/zip  
(11:53) &lt;tfr42&gt;File size    76.4 MB  
(11:57) &lt;tfr42&gt;proposal for the repo names  
(11:57) &lt;tfr42&gt;deegree-workspaces  
(11:57) &lt;tfr42&gt;deegree-workspaces-archived  
(11:58) &lt;tfr42&gt;+1  
(11:58) &lt;StephanR&gt;+1  
(11:59) &lt;copierrj&gt;+1  
(11:59) &lt;stenger&gt;+1  
(12:00) &lt;tfr42&gt;and the ogcri workspace shall go into the deegree-workspaces repo under the name "deegree-workspace-ogcri"  
(12:00) &lt;StephanR&gt;+1  
(12:00) &lt;tfr42&gt;+1  
(12:00) &lt;stenger&gt;+1  
(12:00) &lt;copierrj&gt;+1  
(12:01) &lt;tfr42&gt;https://buildserver.deegree.org/job/deegree-3.4-openjdk8/lastCompletedBuild/testReport/  
(12:06) &lt;tfr42&gt;objective is to get the behaviour of the deegree demo services used by the integration test back to the provious output format (decimal format and not scientific format)  
(12:15) &lt;tfr42&gt;the proposal is to use the most recent versions of the WMS and WFS standards for the demo services only.  
(12:15) &lt;tfr42&gt;So for WMS 1.3.0 and WFS 2.0 only  
(12:16) &lt;copierrj&gt;+1  
(12:16) &lt;StephanR&gt;+1  
(12:16) &lt;stenger&gt;+1  
(12:16) &lt;tfr42&gt;+1  
(12:16) &lt;tfr42&gt;next TMC meeting?  
(12:17) &lt;copierrj&gt;25th of July 11:00h-12:00h  
(12:17) &lt;stenger&gt;+1  
(12:17) &lt;StephanR&gt;+1  
(12:19) &lt;stenger&gt;Bye  
(12:19) &lt;copierrj&gt;bye  
(12:19) &lt;StephanR&gt;bye  
