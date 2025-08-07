# Meeting Minutes 2025-08-06

(17:06) &lt;StephanR&gt;Hi  
(17:06) &lt;julianzz98&gt;hi  
(17:06) &lt;dstenger&gt;Hi  
(17:07) &lt;StephanR&gt;https://meet.google.com/qje-phmt-yow  
(17:11) &lt;dstenger&gt;Let's start  
(17:11) &lt;dstenger&gt;Are there any leftovers from last meeting? https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250723  
(17:12) &lt;dstenger&gt;Status of releases 3.5.15 and 3.6-RC2  
(17:12) &lt;dstenger&gt;Are there any other topics for today?  
(17:13) &lt;dstenger&gt;- Release of deegree 3.6.0  
(17:14) &lt;dstenger&gt;- PRs for deegree3  
(17:14) &lt;dstenger&gt;- PRs for deegree-ogcapi  
(17:14) &lt;dstenger&gt;- CodeSprint in October  
(17:18) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1844  
(17:18) &lt;log-bot&gt;deegree3#1844 Prevent obsolete dependencies to reappear in deegree builds [TMC discussion,dependencies]  
(17:18) &lt;log-bot&gt;deegree3#1844  stephanr opened this issue on 2025-07-23 15:42 * updated 2025-07-23 15:42 * 0 comments  
(17:25) &lt;StephanR&gt;Regarding SBOM, new issue was created https://github.com/deegree/deegree3/issues/1851  
(17:25) &lt;log-bot&gt;deegree3#1851 Generate Software Bill of Materials (SBOM) and publish to repository  
(17:25) &lt;log-bot&gt;deegree3#1851  stephanr opened this issue on 2025-08-06 15:25 * updated 2025-08-06 15:25 * 0 comments  
(17:27) &lt;dstenger&gt;Lets start with status of releases 3.5.15 and 3.6-RC2  
(17:27) &lt;dstenger&gt;Both releases were created  
(17:32) &lt;StephanR&gt;https://download.deegree.org/documentation/3.5.15/html/#_rendering_options  
(17:37) &lt;julianzz98&gt;Broad tests of 3.6-RC2 were successful!  
(17:38) &lt;dstenger&gt;Let's continue with release of deegree 3.6.0  
(17:39) &lt;dstenger&gt;There are two PRs left: https://github.com/deegree/deegree3/milestone/68  
(17:39) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1849  
(17:39) &lt;log-bot&gt;deegree3#1849 Fixes nil properties in GeoJSON (3.6) [bug,WFS,OGCAPI,core]  
(17:39) &lt;log-bot&gt;deegree3#1849  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/nilPropertiesGeoJson-512-3.6  
(17:39) &lt;log-bot&gt;deegree3#1849  build success at 2025-08-06 14:56 see https://buildserver.deegree.org/job/pull-request/job/PR-1849/1/display/redirect  
(17:39) - jmckenna quit (Quit: leaving, ciao! 💤😴)  
(17:40) - jmckenna joined  
(17:46) - dstenger quit (Quit: Client closed)  
(17:51) &lt;StephanR&gt;https://github.com/lat-lon/deegree3/blob/00dd18478c1c9e185267aa780f9aeb7a4bf0d539/deegree-core/deegree-core-base/src/main/java/org/deegree/geojson/GeoJsonWriter.java#L373  
(18:26) &lt;StephanR&gt;I added an comment, that summarizes the discussion, to the PR at https://github.com/deegree/deegree3/pull/1849#issuecomment-3160809623  
(18:26) &lt;log-bot&gt;deegree3#1849 Fixes nil properties in GeoJSON (3.6) [bug,WFS,OGCAPI,core]  
(18:26) &lt;log-bot&gt;deegree3#1849  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/nilPropertiesGeoJson-512-3.6  
(18:26) &lt;log-bot&gt;deegree3#1849  build success at 2025-08-06 14:56 see https://buildserver.deegree.org/job/pull-request/job/PR-1849/1/display/redirect  
(18:26) &lt;StephanR&gt;Postponed this PR for today  
(18:27) &lt;tfr42&gt;+1  
(18:27) &lt;tfr42&gt;+1 (for the comment in PR #1849)  
(18:28) &lt;tfr42&gt;Let's continue  
(18:28) &lt;tfr42&gt;Short status about code sprint:  
(18:28) &lt;tfr42&gt;Code Sprint in Oct. 2025. Prefered is the location in DO Germany. I will ask for an offering and then prepare the funding request.  
(18:30) &lt;tfr42&gt;PR for deegree ogcapi  
(18:30) &lt;StephanR&gt;Great  
(18:30) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/165  
(18:30) &lt;log-bot&gt;deegree-ogcapi#165 Upgraded dependencies deegree to 3.5.15 and maven plugins [dependencies]  
(18:30) &lt;log-bot&gt;deegree-ogcapi#165  tfr42 wants to merge 3 commits (1 files) from lat-lon:fix/DepUpdates-71  
(18:30) &lt;log-bot&gt;deegree-ogcapi#165  build success at 2025-08-06 15:08 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-165/2/display/redirect  
(18:30) &lt;julianzz98&gt;+1  
(18:31) &lt;StephanR&gt;+1  
(18:31) &lt;tfr42&gt;+1  
(18:31) &lt;StephanR&gt;merged  
(18:32) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/167  
(18:32) &lt;log-bot&gt;deegree-ogcapi#167 Fixed base image in Dockerfile to support current Maven version for build [build]  
(18:32) &lt;log-bot&gt;deegree-ogcapi#167  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/dockerfile-71  
(18:32) &lt;log-bot&gt;deegree-ogcapi#167  build success at 2025-07-09 14:35 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-167/1/display/redirect  
(18:32) &lt;StephanR&gt;+1  
(18:32) &lt;julianzz98&gt;+1  
(18:33) &lt;tfr42&gt;+1  
(18:33) &lt;StephanR&gt;merged  
(18:33) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/168  
(18:33) &lt;log-bot&gt;deegree-ogcapi#168 build(deps): bump org.apache.commons:commons-lang3 from 3.14.0 to 3.18.0 [dependencies,java]  
(18:33) &lt;log-bot&gt;deegree-ogcapi#168  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.apache.commons-commons-lang3-3.18.0  
(18:33) &lt;log-bot&gt;deegree-ogcapi#168  build success at 2025-07-12 02:20 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-168/1/display/redirect  
(18:33) &lt;StephanR&gt;+1  
(18:34) &lt;tfr42&gt;+1  
(18:34) &lt;julianzz98&gt;+1  
(18:34) &lt;StephanR&gt;merged  
(18:34) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/166  
(18:34) &lt;log-bot&gt;deegree-ogcapi#166 Improved documentation about usage of ConfigureCollection element [documentation]  
(18:34) &lt;log-bot&gt;deegree-ogcapi#166  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/documentationCollection-71  
(18:34) &lt;log-bot&gt;deegree-ogcapi#166  build success at 2025-07-09 14:38 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-166/1/display/redirect  
(18:35) &lt;julianzz98&gt;+1  
(18:35) &lt;StephanR&gt;+1  
(18:36) &lt;tfr42&gt;+1  
(18:36) &lt;StephanR&gt;merged  
(18:36) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/164  
(18:36) &lt;log-bot&gt;deegree-ogcapi#164 Separated parsing metadata from metadata and configMetadata [enhancement]  
(18:36) &lt;log-bot&gt;deegree-ogcapi#164  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/improvedConfigParsing-584  
(18:36) &lt;log-bot&gt;deegree-ogcapi#164  build success at 2025-07-08 06:20 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-164/1/display/redirect  
(18:37) &lt;julianzz98&gt;+1  
(18:37) &lt;tfr42&gt;+1  
(18:37) &lt;StephanR&gt;+1  
(18:37) &lt;StephanR&gt;merged  
(18:41) &lt;tfr42&gt;I will prepare a bugfix release for deegree ogcapi 1.3.8  
(18:42) &lt;StephanR&gt;+1  
(18:43) &lt;julianzz98&gt;+1  
(18:43) &lt;julianzz98&gt;thanks  
(18:44) &lt;tfr42&gt;And for you information, the upgrade of deegree ogcapi to deegree core API 3.6 is in progress, see issue https://github.com/deegree/deegree-ogcapi/issues/146 and the linked branch.  
(18:44) &lt;log-bot&gt;deegree-ogcapi#146 Upgrade to deegree 3.6 (JDK 17/Jakarta EE 10) [enhancement,inProgress]  
(18:44) &lt;log-bot&gt;deegree-ogcapi#146  tfr42 opened this issue on 2025-03-18 16:09 * updated 2025-07-10 15:01 * 1 comments  
(18:45) &lt;tfr42&gt;Next TMC meeting in 2 weeks  
(18:46) &lt;tfr42&gt;2025-08-20 17:00-18:00  
(18:46) &lt;StephanR&gt;+1  
(18:46) &lt;julianzz98&gt;+1  
(18:46) &lt;tfr42&gt;Thank you and see you soon  
(18:46) &lt;julianzz98&gt;+1 from Dirk  
(18:47) &lt;julianzz98&gt;see you and bye  
