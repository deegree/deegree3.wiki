# TMC Meeting Minutes 2026-06-24

(16:01) &lt;dstenger&gt;Hi  
(16:01) &lt;StephanR&gt;Hi  
(16:01) &lt;StephanR&gt;https://meet.google.com/cvd-idsr-vhy  
(16:04) &lt;tfr42&gt;Hi  
(16:04) &lt;StephanR&gt;Hi  
(16:04) &lt;StephanR&gt;https://meet.google.com/cvd-idsr-vhy  
(17:02) &lt;dstenger&gt;Welcome to the TMC meeting  
(17:03) &lt;dstenger&gt;Are there any leftovers from last meeting? https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260610  
(17:03) &lt;dstenger&gt;I don't see any  
(17:04) &lt;StephanR&gt;me neither  
(17:05) &lt;dstenger&gt;Let' collect topics  
(17:05) &lt;tfr42&gt;What is on our agenda for today?  
(17:05) &lt;dstenger&gt;- FOSS4G Europe  
(17:05) &lt;dstenger&gt;- deegree PRs  
(17:06) &lt;tfr42&gt;- infrastructure PR for Jenkins CI  
(17:07) &lt;tfr42&gt;- first thoughts on issue https://github.com/deegree/deegree3/issues/1962  
(17:07) &lt;log-bot&gt;deegree3#1962 Add AI tool policy to the project [TMC discussion,documentation]  
(17:07) &lt;log-bot&gt;deegree3#1962  tfr42 opened this issue on 2026-06-22 10:56 * updated 2026-06-22 10:56 * 0 comments  
(17:15) &lt;tfr42&gt;Ok, then let's start with PR for our infrastructure  
(17:15) &lt;tfr42&gt;https://github.com/deegree/infrastructure/pull/127  
(17:15) &lt;tfr42&gt;This PR upgrades Jenkins  
(17:16) &lt;dstenger&gt;+1  
(17:16) &lt;StephanR&gt;+1  
(17:16) &lt;tfr42&gt;+1  
(17:17) &lt;StephanR&gt;merged  
(17:18) &lt;dstenger&gt;Let's continue with FOSS4G Europe  
(17:32) &lt;dstenger&gt;Thanks for contributing ideas for the presentation.  
(17:34) &lt;dstenger&gt;I will give a talk about deegree: https://2026.europe.foss4g.org/schedule/talks/#session/CSQXBH/  
(17:34) &lt;dstenger&gt;deegree - Server-side open source software for the geospatial web  
(17:34) &lt;dstenger&gt;Wednesday, July 1, 10:00 AM  
(17:34) &lt;dstenger&gt;A11  
(17:35) &lt;tfr42&gt;Then any thoughts on https://github.com/deegree/deegree3/issues/1962  
(17:35) &lt;log-bot&gt;deegree3#1962 Add AI tool policy to the project [TMC discussion,documentation]  
(17:35) &lt;log-bot&gt;deegree3#1962  tfr42 opened this issue on 2026-06-22 10:56 * updated 2026-06-22 10:56 * 0 comments  
(17:48) &lt;dstenger&gt;I am in favor of the proposal described in the issue  
(18:05) &lt;tfr42&gt;Ok we will continue with some PR  
(18:05) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1960  
(18:05) &lt;log-bot&gt;deegree3#1960 Enhanced CQL2 filter by supporting &lt;, &lt;=, &gt; , &gt;= [enhancement,WMS,OGCAPI]  
(18:05) &lt;log-bot&gt;deegree3#1960  lgoltz wants to merge 1 commits (3 files) from lat-lon:feature/cql2-LessThanGreaterThan-1543  
(18:05) &lt;log-bot&gt;deegree3#1960  build success at 2026-06-15 17:13 see https://buildserver.deegree.org/job/pull-request/job/PR-1960/1/display/redirect  
(18:06) &lt;dstenger&gt;+1  
(18:07) &lt;StephanR&gt;+1  
(18:07) &lt;tfr42&gt;+1  
(18:07) &lt;StephanR&gt;merged  
(18:08) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1958  
(18:08) &lt;log-bot&gt;deegree3#1958 Upgraded dependencies for jaxb, jaxen, logback, spring-boot, primefaces to latest versions [dependencies]  
(18:08) &lt;log-bot&gt;deegree3#1958  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/dependenciesUpdate_3.6.10  
(18:08) &lt;log-bot&gt;deegree3#1958  build pending at 2026-06-24 16:04 see https://buildserver.deegree.org/job/pull-request/job/PR-1958/2/display/redirect  
(18:09) &lt;dstenger&gt;+1  
(18:09) &lt;tfr42&gt;+1  
(18:09) &lt;StephanR&gt;+1  
(18:09) &lt;StephanR&gt;merged  
(18:10) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1959  
(18:10) &lt;log-bot&gt;deegree3#1959 Updated maven owasp and spotbugs plugins to latest versions [CI and build]  
(18:10) &lt;log-bot&gt;deegree3#1959  tfr42 wants to merge 1 commits (2 files) from lat-lon:fix/pluginsUpdate_3.6.10  
(18:10) &lt;log-bot&gt;deegree3#1959  build success at 2026-06-11 13:04 see https://buildserver.deegree.org/job/pull-request/job/PR-1959/1/display/redirect  
(18:12) &lt;StephanR&gt;+1  
(18:12) &lt;dstenger&gt;+1  
(18:14) &lt;tfr42&gt;+1  
(18:14) &lt;StephanR&gt;merged  
(18:15) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1961  
(18:15) &lt;log-bot&gt;deegree3#1961 Fixed NumberFormatException if sqlValue is to long for java integer range [bug,WFS,OGCAPI]  
(18:15) &lt;log-bot&gt;deegree3#1961  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/longQueryParams-1545  
(18:15) &lt;log-bot&gt;deegree3#1961  build success at 2026-06-17 09:05 see https://buildserver.deegree.org/job/pull-request/job/PR-1961/1/display/redirect  
(18:15) &lt;tfr42&gt;+1  
(18:15) &lt;StephanR&gt;+1  
(18:16) &lt;dstenger&gt;+1  
(18:16) &lt;StephanR&gt;merged  
(18:18) &lt;tfr42&gt;Let's call it a day.  
(18:18) &lt;tfr42&gt;The server upgrade is done and our services are back online  
(18:18) &lt;tfr42&gt;When to meet next?  
(18:19) &lt;tfr42&gt;in 2 weeks   
(18:19) &lt;tfr42&gt;8th of July 2026 17:00-18:00 CEST/UTC+2  
(18:19) &lt;StephanR&gt;+1  
(18:19) &lt;dstenger&gt;+  
(18:19) &lt;dstenger&gt;+1  
(18:20) &lt;tfr42&gt;Thank you and talk to you soon!  
(18:23) &lt;dstenger&gt;Bye  
