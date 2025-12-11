# TMC Meeting Minutes 2025-12-10

(17:00) &lt;StephanR&gt;Hi  
(17:01) - tfr45 joined  
(17:01) &lt;tfr45&gt;HI  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/hjg-gxtg-ijm  
(17:02) &lt;julianzz98&gt;hi  
(17:04) - dstenger joined  
(17:04) &lt;dstenger&gt;Hi  
(17:05) &lt;StephanR&gt;Hi  
(17:05) &lt;StephanR&gt;https://meet.google.com/hjg-gxtg-ijm  
(17:13) - copierrj joined  
(17:13) &lt;copierrj&gt;hi  
(17:13) &lt;StephanR&gt;Hi  
(17:13) &lt;StephanR&gt;https://meet.google.com/hjg-gxtg-ijm  
(17:16) &lt;tfr45&gt;Welcome to the last TMC meeting in 2025  
(17:17) &lt;tfr45&gt;Any open tasks from last meeting?  
(17:17) &lt;tfr45&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20251126  
(17:18) &lt;StephanR&gt;- Update on Stale-Bot  
(17:19) &lt;tfr45&gt;- releases https://github.com/deegree/deegree3/releases/tag/deegree-3.6.4  
(17:19) &lt;tfr45&gt;and  
(17:19) &lt;tfr45&gt;https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-2.0.1  
(17:27) &lt;tfr45&gt;Any other topics?  
(17:27) - dstenger quit (Quit: Client closed)  
(17:28) &lt;tfr45&gt;I do have some issues to discuss:  
(17:28) &lt;tfr45&gt;https://github.com/deegree/deegree3/issues/1875  
(17:28) &lt;tfr45&gt;https://github.com/deegree/deegree-ogcapi/issues/182  
(17:28) &lt;log-bot&gt;deegree3#1875 deegree REST API returns 500 Internal Server Error when using /config/validate/wsname on inactive workspace [bug,TMC discussion,rest-api]  
(17:28) &lt;log-bot&gt;deegree3#1875  julianzz98 opened this issue on 2025-10-14 20:07 * updated 2025-12-08 12:14 * 0 comments  
(17:28) &lt;log-bot&gt;deegree-ogcapi#182 Create a seperate webapp without JDBC drivers [feature]  
(17:28) &lt;log-bot&gt;deegree-ogcapi#182  julianzz98 opened this issue on 2025-11-19 11:53 * updated 2025-11-19 12:08 * 0 comments  
(17:29) - dstenger joined  
(17:30) &lt;tfr45&gt;An update on https://github.com/deegree/deegree3/wiki/Working-with-pull-requests#checklist-for-pull-requests  
(17:30) &lt;tfr45&gt;and finally open PR  
(17:31) &lt;tfr45&gt;First status of releases  
(17:31) &lt;tfr45&gt;Both releases have been created deegree webservices 3.6.4  
(17:31) &lt;tfr45&gt;and ogcapi 2.0.1  
(17:32) &lt;tfr45&gt;for ogcapi 2.0.1 there is the following change  
(17:32) &lt;tfr45&gt;https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-2.0.1  
(17:32) &lt;tfr45&gt;https://hub.docker.com/u/deegree  
(17:49) &lt;tfr45&gt;Shall we provide a separate image per web app like deegree/deegree-ogcapi-oracle  
(17:49) &lt;tfr45&gt; or deegree/deegree-ogcapi:2.0-oracle  
(17:49) &lt;tfr45&gt;or with all dialects and no driver:  
(17:49) &lt;tfr45&gt;https://github.com/deegree/deegree-ogcapi/issues/182  
(17:49) &lt;log-bot&gt;deegree-ogcapi#182 Create a seperate webapp without JDBC drivers [feature]  
(17:49) &lt;log-bot&gt;deegree-ogcapi#182  julianzz98 opened this issue on 2025-11-19 11:53 * updated 2025-11-19 12:08 * 0 comments  
(17:53) &lt;tfr45&gt;Here is the new idea:  
(17:53) &lt;tfr45&gt;- we provide web and image with ALL Driver and ALL dialects  
(17:53) &lt;tfr45&gt;- and one webapp and image with NO driver and ALL dialects  
(17:53) &lt;copierrj&gt;+1  
(17:53) &lt;StephanR&gt;+1  
(17:53) &lt;dstenger&gt;+  
(17:53) &lt;dstenger&gt;+1  
(17:54) &lt;tfr45&gt;+1  
(17:54) &lt;tfr45&gt;Same then for deegree webservices where we have  
(17:54) &lt;tfr45&gt;- minimal  
(17:54) &lt;tfr45&gt;- basic  
(17:55) &lt;tfr45&gt;and the old full package including the console and REST API  
(17:57) &lt;StephanR&gt;In general this this a good idea, the question is can be extended if we want to include the jndi drivers for basic (with rest-api) as well?  
(17:58) &lt;tfr45&gt;I would prefere to have NO driver provided in minimal and basic webapp/image  
(17:58) &lt;tfr45&gt;and ALL driver in the full package  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;dstenger&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;julianzz98&gt;+1  
(18:02) &lt;tfr45&gt;+1  
(18:03) &lt;tfr45&gt;Thanks  
(18:05) &lt;tfr45&gt;https://github.com/deegree/deegree3/issues/1875  
(18:05) &lt;log-bot&gt;deegree3#1875 deegree REST API returns 500 Internal Server Error when using /config/validate/wsname on inactive workspace [bug,TMC discussion,rest-api]  
(18:05) &lt;log-bot&gt;deegree3#1875  julianzz98 opened this issue on 2025-10-14 20:07 * updated 2025-12-08 12:14 * 0 comments  
(18:11) &lt;tfr45&gt;Shall we disable the possibility to validate a non active workspace? And when the resource is GET /config/validate/wsname[/path] and the {wsname} is not the current active workspace the API shall responde a Status 404.  
(18:13) &lt;StephanR&gt;If validating an inactive workspace interferes with a running workspace, this endpoint should be removed from the API.  
(18:15) &lt;dstenger&gt;+1  
(18:16) &lt;copierrj&gt;+1  
(18:16) &lt;StephanR&gt;+1  
(18:16) &lt;tfr45&gt;+1  
(18:17) &lt;tfr45&gt;Finally some quick PR  
(18:18) &lt;tfr45&gt;https://github.com/deegree/deegree3/pull/1910  
(18:18) &lt;log-bot&gt;deegree3#1910 Fixed lost decimal places in geometries stored in BLOB Store [bug]  
(18:18) &lt;log-bot&gt;deegree3#1910  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/keepOriginalGeometriesBlobMode-XPLANBOX-4446  
(18:18) &lt;log-bot&gt;deegree3#1910  build success at 2025-12-08 18:38 see https://buildserver.deegree.org/job/pull-request/job/PR-1910/1/display/redirect  
(18:19) &lt;julianzz98&gt;+1  
(18:19) &lt;copierrj&gt;+1  
(18:19) &lt;StephanR&gt;+1  
(18:19) &lt;tfr45&gt;+1  
(18:19) &lt;dstenger&gt;+1  
(18:19) &lt;copierrj&gt;merged  
(18:20) &lt;tfr45&gt;https://github.com/deegree/deegree3/pull/1911  
(18:20) &lt;log-bot&gt;deegree3#1911   Upgraded maven dependencies to latest versions [dependencies]  
(18:20) &lt;log-bot&gt;deegree3#1911  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/upgradeDependencies  
(18:20) &lt;log-bot&gt;deegree3#1911  build success at 2025-12-08 22:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1911/1/display/redirect  
(18:20) &lt;dstenger&gt;+1  
(18:20) &lt;julianzz98&gt;+1  
(18:20) &lt;copierrj&gt;+1  
(18:20) &lt;StephanR&gt;+1  
(18:20) &lt;copierrj&gt;merged  
(18:21) &lt;tfr45&gt;https://github.com/deegree/deegree-ogcapi/pull/188  
(18:21) &lt;log-bot&gt;deegree-ogcapi#188 Upgraded dependencies deegree to 3.6.4 and other and maven plugins [dependencies,build]  
(18:21) &lt;log-bot&gt;deegree-ogcapi#188  lgoltz wants to merge 3 commits (1 files) from lat-lon:fix/dependencyUpgrades-1000  
(18:21) &lt;log-bot&gt;deegree-ogcapi#188  build success at 2025-12-01 18:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-188/2/display/redirect  
(18:21) &lt;dstenger&gt;+1  
(18:21) &lt;julianzz98&gt;+1  
(18:21) &lt;StephanR&gt;+1  
(18:22) &lt;tfr45&gt;+1  
(18:22) &lt;copierrj&gt;+1  
(18:22) &lt;copierrj&gt;merged  
(18:22) &lt;tfr45&gt;https://github.com/deegree/deegree-ogcapi/pull/189  
(18:22) &lt;log-bot&gt;deegree-ogcapi#189 Fixed self, alternate and next links [bug]  
(18:22) &lt;log-bot&gt;deegree-ogcapi#189  lgoltz wants to merge 1 commits (13 files) from lat-lon:fix/mediaTypes-1061  
(18:22) &lt;log-bot&gt;deegree-ogcapi#189  build success at 2025-12-04 18:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-189/1/display/redirect  
(18:23) &lt;tfr45&gt;+1  
(18:24) &lt;dstenger&gt;+1  
(18:24) &lt;copierrj&gt;+1  
(18:24) &lt;julianzz98&gt;+1  
(18:24) &lt;StephanR&gt;+1  
(18:25) &lt;copierrj&gt;merged  
(18:26) &lt;tfr45&gt;Great! Then let's give the users new releases for christmas...  
(18:29) &lt;tfr45&gt;Upgrading ogcapi to deegree core api version 3.6.5 shall be included into deegree ogcapi 2.0.2  
(18:29) &lt;tfr45&gt;Any volunteers providing the PR?  
(18:29) &lt;julianzz98&gt;I can do that  
(18:29) &lt;tfr45&gt;great  
(18:29) &lt;StephanR&gt;Great  
(18:29) &lt;tfr45&gt;Then your votes please  
(18:29) &lt;tfr45&gt;+1  
(18:29) &lt;StephanR&gt;+1  
(18:30) &lt;copierrj&gt;+1  
(18:30) &lt;dstenger&gt;+1  
(18:30) &lt;julianzz98&gt;+1  
(18:31) &lt;tfr45&gt;Thanks, then let's conclude the meeting with the last question for today:  
(18:31) &lt;tfr45&gt;When to meet next?  
(18:32) &lt;copierrj&gt;14th of January 2026?  
(18:32) &lt;dstenger&gt;+1  
(18:32) &lt;tfr45&gt;+1  
(18:32) &lt;StephanR&gt;+1  
(18:32) &lt;copierrj&gt;+1  
(18:33) &lt;tfr45&gt;Have a good time... talk to you next year!  
(18:34) &lt;dstenger&gt;Have a nice Christmas and talk to you next year  
(18:34) &lt;copierrj&gt;likewise!  
(18:34) &lt;copierrj&gt;see you later!  
(18:34) &lt;copierrj&gt;byye  
(18:34) &lt;copierrj&gt;bye  
(18:34) - copierrj quit (Quit: Client closed)  
(18:34) &lt;tfr45&gt;bye  
(18:34) &lt;julianzz98&gt;bye  
(18:34) - julianzz98 quit (Quit: Client closed)  
(18:34) - dstenger quit (Quit: Client closed)  
