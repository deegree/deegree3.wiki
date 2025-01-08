# Meeting Minutes 2025-01-08

(17:04) &lt;copierrj&gt;hi  
(17:04) &lt;tfr42&gt;Hi  
(17:04) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/cqz-buxw-bvc  
(17:04) &lt;dstenger&gt;Hi  
(17:08) &lt;tfr42&gt;Welcome to our first TMC meeting in 2025  
(17:08) &lt;tfr42&gt;The chat log from last TMC meeting  
(17:08) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20241218  
(17:12) &lt;tfr42&gt;What is on our agenda for today?  
(17:14) &lt;tfr42&gt;PR merged after our last meeting to resolve the issues building a release version  
(17:14) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1769  
(17:14) &lt;log-bot_&gt;deegree3#1769 CLOSED NOT-MERGEABLE Fixed release pipeline to use managed credentials from jenkins (3.5) [CI and build]  
(17:14) &lt;log-bot_&gt;deegree3#1769  tfr42 wants to merge 1 commits (1 files) from deegree:fix/releaseWithJenkins_3.5  
(17:14) &lt;log-bot_&gt;deegree3#1769  build success at 2024-12-27 20:12 see https://buildserver.deegree.org/job/pull-request/job/PR-1769/1/display/redirect  
(17:14) &lt;tfr42&gt;release 3.5.9 is available  
(17:14) &lt;tfr42&gt;https://github.com/deegree/deegree3/releases/tag/deegree-3.5.9  
(17:15) &lt;copierrj&gt;cool!  
(17:15) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/139  
(17:15) &lt;log-bot_&gt;deegree-ogcapi#139 CLOSED NOT-MERGEABLE Fixed release pipeline to use managed credentials from jenkins ci [build]  
(17:15) &lt;log-bot_&gt;deegree-ogcapi#139  tfr42 wants to merge 1 commits (1 files) from deegree:fix/releasePipeline-71  
(17:15) &lt;log-bot_&gt;deegree-ogcapi#139  build success at 2024-12-23 02:51 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-139/1/display/redirect  
(17:16) &lt;tfr42&gt;deegree-ogcapi 1.3.3 is available  
(17:16) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-1.3.3  
(17:17) &lt;tfr42&gt;The documentation of the changes is in issue  
(17:17) &lt;tfr42&gt;https://github.com/deegree/infrastructure/issues/76#issuecomment-2565971687  
(17:20) &lt;tfr42&gt;The last PR we need to merge is for the main branch  
(17:22) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1768  
(17:22) &lt;log-bot_&gt;deegree3#1768 Fixed release pipeline to use managed credentials from jenkins (3.6) [CI and build]  
(17:22) &lt;log-bot_&gt;deegree3#1768  tfr42 wants to merge 1 commits (1 files) from deegree:fix/releaseWithJenkins-1464  
(17:22) &lt;log-bot_&gt;deegree3#1768  build success at 2024-12-27 20:01 see https://buildserver.deegree.org/job/pull-request/job/PR-1768/1/display/redirect  
(17:22) - copierrj quit (Quit: Client closed)  
(17:23) &lt;tfr42&gt;https://buildserver.deegree.org/job/internal/job/deploy_branch_pipeline/25/consoleFull  
(17:23) &lt;tfr42&gt;+ mvn -B -C -P integration-tests,oracle,handbook -Drepo.username=deploy -Drepo.password=**** clean deploy  
(17:23) &lt;tfr42&gt;Picked up JAVA_TOOL_OPTIONS: -Dmaven.ext.class.path="/var/jenkins_home/jobs/internal/jobs/deploy_branch_pipeline/workspace@tmp/withMaven51221939/pipeline-maven-spy.jar" -Dorg.jenkinsci.plugins.pipeline.maven.reportsFolder="/var/jenkins_home/jobs/internal/jobs/deploy_branch_pipeline/workspace@tmp/withMaven51221939"   
(17:23) - copierrj joined  
(17:24) &lt;tfr42&gt;Masking supported pattern matches of $PASSWORD_VAR  
(17:24) &lt;StephanR&gt;see https://maven.apache.org/settings.html for direct access environment on settings.xml like ${env.PASSWORD_VAR}  
(17:25) &lt;tfr42&gt;We can verify this by using the testdrive project and build job  
(17:25) &lt;tfr42&gt;https://buildserver.deegree.org/job/internal/job/testdrive/  
(17:29) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1768  
(17:29) &lt;tfr42&gt;Votes  
(17:30) &lt;dstenger&gt;+1  
(17:30) &lt;StephanR&gt;+1  
(17:30) &lt;copierrj&gt;+1  
(17:31) &lt;tfr42&gt;+1  
(17:31) &lt;StephanR&gt;merged  
(17:32) &lt;tfr42&gt;Cool  
(17:32) &lt;tfr42&gt;Now we can prepare a pre release on main  
(17:32) &lt;tfr42&gt;Version 3.6.0-pre3  
(17:33) &lt;copierrj&gt;+1  
(17:33) &lt;StephanR&gt;+1  
(17:33) &lt;dstenger&gt;+1  
(17:34) &lt;tfr42&gt;+1  
(17:34) &lt;tfr42&gt;The Release Job is started  
(17:34) &lt;tfr42&gt;https://buildserver.deegree.org/view/All/job/deegree-3.6-release-pipeline/9/  
(17:35) &lt;tfr42&gt;Let's continue with questions from user posted to github  
(17:35) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1766  
(17:35) &lt;log-bot_&gt;deegree3#1766 Java: UnknownCRSException: The specified CRS 'EPSG:4326' is not known. [question,core]  
(17:35) &lt;log-bot_&gt;deegree3#1766  johan974 opened this issue on 2024-12-13 12:15 * updated 2025-01-07 17:32 * 1 comments  
(17:42) &lt;tfr42&gt;We got feedback from the contributor of https://github.com/deegree/deegree3/pull/1765  
(17:42) &lt;log-bot_&gt;deegree3#1765 Improvements for writing GeoJson for GML with nested geometries [enhancement,WMS]  
(17:42) &lt;log-bot_&gt;deegree3#1765  stempler wants to merge 2 commits (4 files) from stempler:fix/govserv-geojson  
(17:42) &lt;log-bot_&gt;deegree3#1765  build success at 2024-12-18 18:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1765/2/display/redirect  
(17:54) &lt;tfr42&gt;Your votes  
(17:55) &lt;copierrj&gt;+1  
(17:55) &lt;StephanR&gt;+1  
(17:56) &lt;tfr42&gt;0  
(17:56) &lt;dstenger&gt;0  
(18:00) &lt;StephanR&gt;merged  
(18:00) &lt;tfr42&gt;For the deegree-ogcapi  
(18:00) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/138  
(18:00) &lt;log-bot_&gt;deegree-ogcapi#138 Fixed formatting of Java source code using spring-javaformat-maven plugin [enhancement,build]  
(18:00) &lt;log-bot_&gt;deegree-ogcapi#138  tfr42 wants to merge 1 commits (154 files) from lat-lon:fix/formatting-125  
(18:00) &lt;log-bot_&gt;deegree-ogcapi#138  build success at 2024-12-30 22:53 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-138/3/display/redirect  
(18:01) &lt;dstenger&gt;+1  
(18:01) &lt;copierrj&gt;+1  
(18:02) &lt;tfr42&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:03) &lt;StephanR&gt;merged  
(18:03) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/140  
(18:03) &lt;log-bot_&gt;deegree-ogcapi#140 Upgraded dependencies and maven plugins [build]  
(18:03) &lt;log-bot_&gt;deegree-ogcapi#140  tfr42 wants to merge 1 commits (2 files) from lat-lon:fix/upgradedDependencies-71  
(18:03) &lt;log-bot_&gt;deegree-ogcapi#140  build success at 2024-12-30 22:52 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-140/3/display/redirect  
(18:03) &lt;tfr42&gt;+1  
(18:03) &lt;StephanR&gt;+1  
(18:03) &lt;copierrj&gt;+1  
(18:03) &lt;dstenger&gt;+1  
(18:03) &lt;StephanR&gt;merged  
(18:04) &lt;tfr42&gt;I do propose to build a release version 1.3.4 of deegree-ogcapi  
(18:04) &lt;dstenger&gt;+1  
(18:04) &lt;copierrj&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) &lt;tfr42&gt;Cool! I will run the release pipeline later  
(18:04) &lt;tfr42&gt;Thanks  
(18:05) &lt;tfr42&gt;Next TMC meeting 2025-02-22 1700-1800  
(18:05) &lt;dstenger&gt;+1  
(18:05) &lt;StephanR&gt;+1  
(18:05) &lt;tfr42&gt;+1  
(18:06) &lt;copierrj&gt;+1  
(18:06) &lt;tfr42&gt;Thanks  
(18:06) &lt;tfr42&gt;Bye  
