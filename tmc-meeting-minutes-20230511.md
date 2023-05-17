# Meeting Minutes 2023-05-11

(10:10) ~ Check for Updates...  
(10:26) - tfr42 joined  
(10:33) - tfr42 quit (Ping timeout: 264 seconds)  
(10:36) - tfr joined  
(10:36) - tfr42 joined  
(10:38) ~ Connection closed  
(10:39) ~ Connect...  OK  
(10:39) - Nickname is already in use. (StephanR)  
(10:39) - You are now in #deegree  
(10:39) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at https://www.deegree.org and our wiki at https://github.com/deegree/deegree3/wiki with lots of extra info. Check out a running system at https://www.deegree.org/demo/ and follow us on twitter @deegree_org.  
(10:39) - Topic was set by StephanR in 03.12.2022 at 11:54:41  
(10:39) - https://www.deegree.org (#deegree)  
(10:40) - StephanR quit (Ping timeout: 240 seconds)  
(10:40) - log-bot quit (Remote host closed the connection)  
(10:42) - log-bot joined  
(10:43) &lt;tfr&gt;Hi and welcome to the deegree community code sprint  
(10:43) &lt;StephanR2&gt;Hello  
(10:46) &lt;julianzz[m]&gt;hello  
(10:47) - stenger joined  
(10:49) - stenger quit (Client Quit)  
(10:53) - jmckenna joined  
(10:57) - jmckenna quit (Ping timeout: 240 seconds)  
(10:59) - stenger joined  
(11:01) - stenger quit (Client Quit)  
(11:01) - stenger joined  
(11:01) - stenger quit (Client Quit)  
(11:37) - lgoltz[m] joined  
(11:44) - jmckenna joined  
(11:48) - jmckenna quit (Ping timeout: 246 seconds)  
(11:50) - dstenger[m] joined  
(11:55) - tfr quit (Ping timeout: 246 seconds)  
(11:56) - tfr42 quit (Ping timeout: 240 seconds)  
(11:58) - jmckenna joined  
(11:59) - tfr42 joined  
(12:00) &lt;lgoltz[m]&gt;http://deegree3-demo.deegree.org/utah-workspace/services?SERVICE=WMS&VERSION=1.1.1&REQUEST=GetFeatureInfo&BBOX=-113.59293044231728231,39.8263139704678153,-113.16734742896798593,40.728806591741197&SRS=EPSG:4326&WIDTH=398&HEIGHT=844&LAYERS=dominantvegetation&STYLES=&FORMAT=image/png&QUERY_LAYERS=dominantvegetation&INFO_FORMAT=text/html&X=304&Y=458  
(12:04) - tfr joined  
(12:32) &lt;StephanR2&gt;Running deegree demo-container with english language will create the decimal formatting issue  
(12:32) &lt;StephanR2&gt;with "docker run -it --rm -p 8080:8080 -e LANG=en_US.UTF-8 ..." i cloud reproduce it  
(12:33) &lt;StephanR2&gt;the same issue occours with LANG=de_DE.UTF-8 as well  
(12:38) &lt;StephanR2&gt;I think my browser fooled me, and displayed a cache so i am still testing locally to reproduce it  
(12:49) &lt;StephanR2&gt;I cant see any differences running a same container build locally (with same environment)  
(12:50) &lt;StephanR2&gt;Should we maybe try a newer version of deegree for the demo-server as it is still using the old version 3.4.16  
(12:50) &lt;StephanR2&gt;?  
(13:19) &lt;tfr&gt;Yes  
(13:19) &lt;tfr&gt;Please upgrade to 3.4.33  
(13:20) &lt;dstenger[m]&gt;+1  
(13:20) - copierrj joined  
(13:21) &lt;StephanR2&gt;https://github.com/deegree/infrastructure/pull/68  
(13:21) &lt;copierrj&gt;+1  
(13:21) &lt;tfr&gt;+1  
(13:21) &lt;dstenger[m]&gt;+1  
(13:22) &lt;StephanR2&gt;+1  
(13:22) &lt;StephanR2&gt;merged  
(13:25) &lt;StephanR2&gt;The environment is updated, so unattended-upgrade will include it on the next run  
(13:25) &lt;copierrj&gt;cool  
(13:32) - tfr42 quit (Ping timeout: 240 seconds)  
(13:33) - tfr quit (Ping timeout: 256 seconds)  
(13:48) - tfr joined  
(13:52) - tfr quit (Ping timeout: 265 seconds)  
(14:04) - tfr42 joined  
(14:09) - tfr42 quit (Ping timeout: 264 seconds)  
(14:21) - tfr joined  
(14:26) - tfr quit (Ping timeout: 240 seconds)  
(14:28) - copierrj quit (Quit: Client closed)  
(14:33) - tfr42 joined  
(14:33) - copierrj joined  
(14:34) - tfr joined  
(14:40) - log-bot quit (Remote host closed the connection)  
(14:45) - log-bot joined  
(14:45) &lt;StephanR2&gt;Test to see if the log-bot is working again: https://github.com/deegree/infrastructure/pull/68  
(15:02) &lt;StephanR2&gt;The failing remote tests have been fixed through recreating the demo-services  
(15:03) &lt;copierrj&gt;great!  
(16:10) &lt;tfr&gt;+1  
(16:28) &lt;lgoltz[m]&gt;Branch containing push of schemas files to schemas.deegee.org/core: https://github.com/deegree/infrastructure/tree/changeSchemaFolder-1495  
(16:38) &lt;julianzz[m]&gt;https://github.com/deegree/deegree3/pull/1472 is now ready to be merged, if approved by the TMC  
(16:38) &lt;log-bot&gt;deegree3#1472 Update the schemaLocation URL in config templates to be valid [bug,website,documentation,console]  
(16:38) &lt;log-bot&gt;deegree3#1472  julianzz98 wants to merge 4 commits (8 files) from lat-lon:fixSchemaLocaton-154-8781  
(16:58) &lt;tfr&gt;Uploading of the uncoupled workspaces is done by https://buildserver.deegree.org/view/misc/job/internal/job/upload-workspace-zip/  
(17:45) &lt;tfr&gt;I will disable all outdated and unused build job under https://buildserver.deegree.org/view/All/job/deegree-3.4/  
(17:45) &lt;tfr&gt;Any objections?  
(17:48) - copierrj quit (Ping timeout: 245 seconds)  
(17:53) &lt;tfr&gt;build jobs are no disabled  
(17:58) &lt;StephanR2&gt;https://github.com/deegree/infrastructure/pull/70  
(18:02) &lt;StephanR2&gt;+1  
(18:03) - copierrj joined  
(18:03) &lt;StephanR2&gt;https://github.com/deegree/infrastructure/pull/70  
(18:04) &lt;copierrj&gt;+1  
(18:07) &lt;tfr&gt;may require downgrade of the base image to tomcat9 with jdk 1.8 for deegree 3.4  
(18:07) &lt;StephanR2&gt;postponed for further testing  
(18:18) &lt;tfr&gt;Proposal for clean up Jenkins CI https://github.com/deegree/infrastructure/issues/72  
(18:36) &lt;copierrj&gt;+1 