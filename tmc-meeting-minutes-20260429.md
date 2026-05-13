# TMC Meeting Minutes 2026-04-29

(16:59) &lt;dstenger&gt;Hi  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;.  
(17:02) &lt;julianzz98&gt;hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/bar-kzfz-iav  
(17:11) &lt;dstenger&gt;Are there any leftovers from last meeting? https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260415  
(17:12) - tfr42 joined  
(17:16) &lt;dstenger&gt;we might pick up https://github.com/deegree/deegree3/issues/1944 again  
(17:16) &lt;log-bot&gt;deegree3#1944 Duplicate coordinates when converting complex geometry into a polygon [core]  
(17:16) &lt;log-bot&gt;deegree3#1944  com2ghz opened this issue on 2026-04-15 07:27 * updated 2026-04-15 15:52 * 0 comments  
(17:16) &lt;dstenger&gt;Let's collect topics for this meeting  
(17:17) &lt;dstenger&gt;- Update of reference implementations  
(17:18) &lt;dstenger&gt;- FOSS4G in Timisoara  
(17:18) &lt;dstenger&gt;- PRs  
(17:20) &lt;dstenger&gt;Lets start with FOSS4G: Good news, deegree talk was accepted  
(17:22) &lt;StephanR&gt;side note there is already an issue regarding server update https://github.com/deegree/infrastructure/issues/120  
(17:22) &lt;dstenger&gt;Let's continue with reference implementations  
(17:22) - copierrj joined  
(17:23) &lt;copierrj&gt;hi  
(17:23) &lt;julianzz98&gt;hi  
(17:23) &lt;julianzz98&gt;https://meet.google.com/bar-kzfz-iav  
(17:23) &lt;StephanR&gt;Hi  
(17:31) &lt;StephanR&gt;Regarding the ogcri i will check this out on monday  
(17:31) &lt;julianzz98&gt;docker compose version  
(17:31) &lt;julianzz98&gt;Docker Compose version v2.36.2  
(17:31) &lt;julianzz98&gt;docker --version  
(17:31) &lt;julianzz98&gt;Docker version 28.2.2, build e6534b4  
(17:32) &lt;julianzz98&gt;used for the local tests of https://github.com/deegree/infrastructure/pull/122  
(17:32) - dstenger quit (Quit: Client closed)  
(17:33) - dstenger joined  
(17:33) &lt;dstenger&gt;we will work on an update of the environment on Monday  
(17:34) &lt;dstenger&gt;Let's continue with PRs  
(17:35) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1948  
(17:35) &lt;log-bot&gt;deegree3#1948 Updated maven plugins to latest versions [CI and build]  
(17:35) &lt;log-bot&gt;deegree3#1948  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/pluginsUpdate-3.6.8  
(17:35) &lt;log-bot&gt;deegree3#1948  build success at 2026-04-28 16:22 see https://buildserver.deegree.org/job/pull-request/job/PR-1948/2/display/redirect  
(17:35) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1948  
(17:36) &lt;julianzz98&gt;+1  
(17:36) &lt;dstenger&gt;+1  
(17:36) &lt;StephanR&gt;+1  
(17:37) &lt;copierrj&gt;+1  
(17:37) &lt;copierrj&gt;merged  
(17:37) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1947  
(17:37) &lt;log-bot&gt;deegree3#1947 Updated dependencies for JAXB, Jaxen, GDAL, Faces, Primefaces and Spring Boot [dependencies]  
(17:37) &lt;log-bot&gt;deegree3#1947  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/dependenciesUpdate-3.6.8  
(17:37) &lt;log-bot&gt;deegree3#1947  build success at 2026-04-27 11:18 see https://buildserver.deegree.org/job/pull-request/job/PR-1947/1/display/redirect  
(17:45) - tfr42 quit (Ping timeout: 245 seconds)  
(17:46) - copierrj quit (Quit: Client closed)  
(17:50) - copierrj joined  
(17:50) &lt;dstenger&gt;+1  
(17:57) &lt;StephanR&gt;+1  
(17:58) - tfr42 joined  
(17:59) &lt;copierrj&gt;+1  
(17:59) &lt;julianzz98&gt;+1  
(17:59) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/1415  
(17:59) &lt;log-bot&gt;deegree3#1415 Improve usage of GDAL by deegree [enhancement]  
(17:59) &lt;log-bot&gt;deegree3#1415  dstenger opened this issue on 2022-10-19 16:00 * updated 2023-05-12 13:30 * 2 comments  
(18:00) &lt;copierrj&gt;merged  
(18:02) &lt;StephanR&gt;I added a comment to 1415 regarding todays discussion  
(18:02) &lt;dstenger&gt;https://github.com/deegree/deegree-ogcapi/pull/201  
(18:02) &lt;log-bot&gt;deegree-ogcapi#201 Updated maven plugins to latest versions [build]  
(18:02) &lt;log-bot&gt;deegree-ogcapi#201  tfr42 wants to merge 1 commits (2 files) from lat-lon:fix/updatePlugins-2.0.5  
(18:02) &lt;log-bot&gt;deegree-ogcapi#201  build success at 2026-04-27 19:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-201/1/display/redirect  
(18:02) &lt;copierrj&gt;+1  
(18:03) &lt;julianzz98&gt;+1  
(18:03) - tfr42 quit (Ping timeout: 244 seconds)  
(18:03) &lt;StephanR&gt;+1  
(18:03) &lt;copierrj&gt;emrged  
(18:03) &lt;dstenger&gt;+1  
(18:03) &lt;copierrj&gt;*merged  
(18:04) &lt;dstenger&gt;https://github.com/deegree/deegree-ogcapi/pull/202  
(18:04) &lt;log-bot&gt;deegree-ogcapi#202 Updated dependencies for JAXB, Swagger, JUnit, and Mockito to latest bugfix versions [dependencies]  
(18:04) &lt;log-bot&gt;deegree-ogcapi#202  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/updateDependencies-2.0.5  
(18:04) &lt;log-bot&gt;deegree-ogcapi#202  build success at 2026-04-28 11:51 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-202/1/display/redirect  
(18:04) &lt;julianzz98&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) &lt;dstenger&gt;+1  
(18:05) &lt;copierrj&gt;+1  
(18:05) &lt;copierrj&gt;emrged  
(18:05) &lt;copierrj&gt;*merged  
(18:05) &lt;julianzz98&gt;https://github.com/deegree/deegree-ogcapi/pull/203  
(18:05) &lt;log-bot&gt;deegree-ogcapi#203 NOT-MERGEABLE Updated org.webjars:swagger-ui to version 5.32.5 [dependencies]  
(18:05) &lt;log-bot&gt;deegree-ogcapi#203  tfr42 wants to merge 2 commits (2 files) from lat-lon:fix/updateSwaggerUI-webjars-2.0.5  
(18:05) &lt;log-bot&gt;deegree-ogcapi#203  build success at 2026-04-28 23:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-203/2/display/redirect  
(18:12) - tfr42 joined  
(18:15) &lt;julianzz98&gt;+1  
(18:15) &lt;copierrj&gt;+1  
(18:15) &lt;StephanR&gt;+1  
(18:15) &lt;dstenger&gt;+1  
(18:15) &lt;copierrj&gt;merged  
(18:16) &lt;julianzz98&gt;https://github.com/deegree/deegree-ogcapi/pull/204  
(18:16) &lt;log-bot&gt;deegree-ogcapi#204 Upgraded dependency deegree to 3.6.8 [dependencies]  
(18:16) &lt;log-bot&gt;deegree-ogcapi#204  julianzz98 wants to merge 1 commits (1 files) from lat-lon:fix/upgradeDeegreeDependency-1412  
(18:16) &lt;log-bot&gt;deegree-ogcapi#204  build error at 2026-04-29 11:49 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-204/1/display/redirect  
(18:16) &lt;julianzz98&gt;+1  
(18:21) &lt;dstenger&gt;+1 (when 3.6.8 was released and build was successful)  
(18:21) &lt;StephanR&gt;+1 (after 3.6.8 was build and the pr run successfully)  
(18:21) &lt;copierrj&gt;+1 (merge after CI is happy)  
(18:24) &lt;tfr42&gt;+1 (when CI job completes s  
(18:25) &lt;copierrj&gt;Release both deegree3 and deegree-ogcapi?  
(18:25) &lt;tfr42&gt;+1  
(18:25) &lt;dstenger&gt;+1  
(18:25) &lt;copierrj&gt;+1  
(18:25) &lt;StephanR&gt;+1  
(18:25) &lt;tfr42&gt;I can prepare the releases  
(18:25) &lt;StephanR&gt;Great  
(18:26) &lt;copierrj&gt;next meeting: 13th of May  
(18:26) &lt;tfr42&gt;+1  
(18:26) &lt;julianzz98&gt;+1  
(18:26) &lt;dstenger&gt;+1  
(18:26) &lt;copierrj&gt;17:00h CET  
(18:26) &lt;copierrj&gt;+1  
(18:26) &lt;StephanR&gt;+1  
(18:26) &lt;tfr42&gt;+1  
(18:27) &lt;copierrj&gt;bye  
(18:27) - copierrj quit (Quit: Client closed)  
(18:27) &lt;StephanR&gt;bye  
(18:27) &lt;dstenger&gt;Bye  
