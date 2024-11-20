# Meeting Minutes 2024-11-20

(17:10) &lt;copierrj&gt;hi  
(17:10) &lt;StephanR&gt;Hi  
(17:10) &lt;tfr42&gt;Hi  
(17:10) &lt;StephanR&gt;https://meet.google.com/sox-wdey-ror  
(17:10) &lt;tfr42&gt;Welcome to our TMC meeting  
(17:12) &lt;tfr42&gt;Chat log from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20241106  
(17:12) &lt;tfr42&gt;Any open tasks?  
(17:12) &lt;tfr42&gt;I have to report that building the releases failed  
(17:13) &lt;tfr42&gt;Again the release perform step failed due to missing access rights. The deploy token is missing the permission to push.  
(17:16) &lt;tfr42&gt;https://buildserver.deegree.org/view/All/job/deegree-3.5/job/deegree-3.5-release-pipeline/38/console  
(17:16) &lt;tfr42&gt;https://buildserver.deegree.org/view/All/job/deegree-3.6-release-pipeline/8/console  
(17:20) &lt;StephanR&gt;https://docs.github.com/en/authentication/troubleshooting-ssh/deleted-or-missing-ssh-keys  
(17:23) &lt;tfr42&gt;deegree3 repo is using the deploy key starting with eedY+q used last within 4 months  
(17:23) &lt;tfr42&gt;deegree-ogcapi is using the key starting with DG3KFojK used last week  
(17:26) &lt;tfr42&gt;The workaround applied for releasing deegree-ogcapi documented in https://github.com/deegree/infrastructure/issues/76#issuecomment-2288917521 may be required for the deegree3 repo too.  
(17:34) &lt;tfr42&gt;Ok, we need to review and rework the usages of credentials within Jenkins  
(17:34) &lt;tfr42&gt;I will try to find a solution  
(17:35) &lt;tfr42&gt;Let's move on with topics to be discussed today  
(17:36) &lt;tfr42&gt;What is on our agend?  
(17:36) - dstenger21 quit (Ping timeout: 256 seconds)  
(17:37) - dstenger joined  
(17:37) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1763  
(17:37) &lt;log-bot_&gt;deegree3#1763 Update documentation for minor release of deegree 3.6 [enhancement,TMC discussion,documentation]  
(17:37) &lt;log-bot_&gt;deegree3#1763  julianzz98 wants to merge 10 commits (85 files) from lat-lon:updateDeegreeDocu-1543  
(17:37) &lt;log-bot_&gt;deegree3#1763  build success at 2024-11-18 21:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1763/1/display/redirect  
(17:37) &lt;StephanR&gt;Pull Requests for Website deegree.org  
(17:37) &lt;tfr42&gt;Pull Requests for deegree-ogcapi  
(17:38) &lt;dstenger&gt;Pull Requests for deegree3  
(17:39) &lt;tfr42&gt;Prepare AGM Slides for FOSS4G 2024 in Belem  
(17:45) &lt;tfr42&gt;The slide for deegree has been updated. And can be reviewed.  
(17:46) &lt;tfr42&gt;Link to AGM slides sent via private channel  
(17:51) &lt;julianzz98&gt;Thanks for the feedback of the presentation!  
(17:51) &lt;julianzz98&gt;Its noted and will be implemented accordingly  
(17:55) - dstenger quit (Quit: Client closed)  
(17:55) - dstenger joined  
(17:56) &lt;tfr42&gt;Let's start with urgend fixes:   
(17:56) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1761  
(17:56) &lt;log-bot_&gt;deegree3#1761 Upgraded Primefaces to latest bugfix version 14.0.6 to resolve critical CVE (3.5) [ready,console,CVE,dependencies]  
(17:56) &lt;log-bot_&gt;deegree3#1761  tfr42 wants to merge 3 commits (2 files) from lat-lon:fix/3.5-primefacesCVE  
(17:56) &lt;log-bot_&gt;deegree3#1761  build success at 2024-11-13 12:01 see https://buildserver.deegree.org/job/pull-request/job/PR-1761/1/display/redirect  
(17:56) &lt;tfr42&gt;Similar PR for 3.6 line:  
(17:56) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1762  
(17:56) &lt;log-bot_&gt;deegree3#1762 Upgraded Primefaces and other dependencies to latest bugfix version (3.6) [dependencies]  
(17:56) &lt;log-bot_&gt;deegree3#1762  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/3.6-upgradePrimefacesAndOtherDeps  
(17:56) &lt;log-bot_&gt;deegree3#1762  build success at 2024-11-18 13:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1762/1/display/redirect  
(17:57) &lt;dstenger&gt;+1  
(17:57) &lt;copierrj&gt;+1  
(17:57) &lt;julianzz98&gt;+1  
(17:58) &lt;StephanR&gt;+1 (both)  
(17:58) &lt;tfr42&gt;+1 (for both PR)  
(17:58) &lt;copierrj&gt;+1 (both)  
(17:58) &lt;dstenger&gt;+1 for both  
(17:58) - dstenger quit (Client Quit)  
(17:58) - dstenger joined  
(18:00) &lt;julianzz98&gt;+1 (both)  
(18:00) &lt;copierrj&gt;both merged  
(18:00) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1742  
(18:00) &lt;log-bot_&gt;deegree3#1742 NOT-MERGEABLE Upgraded Spring Boot to v3.3.5 [ready,dependencies]  
(18:00) &lt;log-bot_&gt;deegree3#1742  tfr42 wants to merge 2 commits (1 files) from lat-lon:fix/upgradeSpringBoot-1464  
(18:00) &lt;log-bot_&gt;deegree3#1742  build success at 2024-11-18 12:01 see https://buildserver.deegree.org/job/pull-request/job/PR-1742/5/display/redirect  
(18:01) - copierrj quit (Quit: Client closed)  
(18:01) &lt;StephanR&gt;+1  
(18:01) - copierrj joined  
(18:01) &lt;copierrj&gt;+1  
(18:01) &lt;dstenger&gt;+1  
(18:01) &lt;tfr42&gt;+1  
(18:02) &lt;copierrj&gt;merged  
(18:03) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1759  
(18:03) &lt;log-bot_&gt;deegree3#1759 Fix missing JobBuilderFactory bean in GmlLoaderConfiguration [bug,tools,core]  
(18:03) &lt;log-bot_&gt;deegree3#1759  julianzz98 wants to merge 3 commits (5 files) from lat-lon:fix/gmlLoaderNoQualifyingBean-10115  
(18:03) &lt;log-bot_&gt;deegree3#1759  build success at 2024-11-07 05:56 see https://buildserver.deegree.org/job/pull-request/job/PR-1759/2/display/redirect  
(18:04) &lt;tfr42&gt;This PR is fixing a bug and re-enables the usage of the GmlLoader   
(18:04) &lt;dstenger&gt;+1  
(18:04) &lt;julianzz98&gt;+1  
(18:04) &lt;tfr42&gt;+1  
(18:06) &lt;copierrj&gt;+1  
(18:06) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1759/files#diff-906bf69573c9502a5498ae9004fdce16fd2d6f28e77667f3423b9b63e5a03075R221-R234 creates a H2 database instance, is this intended oder only for the tests ?  
(18:10) &lt;StephanR&gt;+1  
(18:10) &lt;copierrj&gt;merged  
(18:11) &lt;StephanR&gt;https://github.com/deegree/deegree.github.io/pull/4  
(18:11) &lt;log-bot_&gt;deegree.github.io#4 Update jQuery in asserts and update sidepanel  
(18:11) &lt;log-bot_&gt;deegree.github.io#4  stephanr wants to merge 2 commits (2 files) from deegree:enhancement/update-library-and-sidepanel  
(18:12) &lt;julianzz98&gt;Great!  
(18:12) &lt;julianzz98&gt;+1  
(18:12) &lt;copierrj&gt;+1  
(18:12) &lt;StephanR&gt;+1  
(18:12) &lt;dstenger&gt;+1  
(18:12) &lt;tfr42&gt;+1  
(18:13) &lt;copierrj&gt;merged  
(18:13) &lt;StephanR&gt;https://github.com/deegree/deegree.github.io/pull/5  
(18:13) &lt;log-bot_&gt;deegree.github.io#5 Remove misleading reference to WCS [question]  
(18:13) &lt;log-bot_&gt;deegree.github.io#5  stephanr wants to merge 1 commits (2 files) from deegree:enhancement/remove-misleading-reference-to-wcs  
(18:13) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1753  
(18:13) &lt;log-bot_&gt;deegree3#1753 WCS support in deegree [TMC discussion,website,documentation]  
(18:13) &lt;log-bot_&gt;deegree3#1753  dstenger opened this issue on 2024-10-23 15:46 * updated 2024-11-20 15:48 * 1 comments  
(18:14) &lt;julianzz98&gt;+1  
(18:14) &lt;copierrj&gt;+1  
(18:15) &lt;dstenger&gt;+1  
(18:15) &lt;tfr42&gt;I do propose to remove that WCS is supported from the website  
(18:15) &lt;tfr42&gt;+1  
(18:15) &lt;StephanR&gt;+1  
(18:15) &lt;copierrj&gt;merged  
(18:17) &lt;copierrj&gt;https://github.com/deegree/deegree3/issues/1753#issuecomment-2489155620  
(18:18) &lt;tfr42&gt;One PR deegree-ogcapi  
(18:18) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/133  
(18:18) &lt;log-bot_&gt;deegree-ogcapi#133 Fix serverUrl in OpenAPI document [enhancement,ready]  
(18:18) &lt;log-bot_&gt;deegree-ogcapi#133  lgoltz wants to merge 3 commits (4 files) from lat-lon:fix/serverUrlInOpenAPI-9925-198  
(18:18) &lt;log-bot_&gt;deegree-ogcapi#133  build success at 2024-11-05 10:49 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-133/1/display/redirect  
(18:20) &lt;StephanR&gt;+1  
(18:20) &lt;tfr42&gt;+1  
(18:20) &lt;copierrj&gt;+1  
(18:20) &lt;dstenger&gt;+1  
(18:20) &lt;julianzz98&gt;+1  
(18:20) &lt;copierrj&gt;merged  
(18:21) &lt;tfr42&gt;That's it for today....  
(18:22) &lt;StephanR&gt;Next Meeting on 2024-12-04 17:00-18:00 ?  
(18:22) &lt;copierrj&gt;+1  
(18:23) - julianzz98 quit (Quit: Client closed)  
(18:24) &lt;dstenger&gt;0  
(18:24) &lt;tfr42&gt;Next TMC meeting in 2 weeks:  
(18:24) &lt;tfr42&gt;2024-12-04 1700-1800 CET  
(18:24) &lt;tfr42&gt;+1  
(18:24) &lt;copierrj&gt;+1  
(18:24) &lt;StephanR&gt;+1  
(18:24) &lt;tfr42&gt;Ok! then talk to you soon  
(18:24) &lt;copierrj&gt;bye  
(18:24) - julianzz98 joined  
(18:24) &lt;tfr42&gt;Bye  
(18:24) - copierrj quit (Quit: Client closed)  
(18:24) - julianzz98 quit (Client Quit)  
(18:25) &lt;dstenger&gt;Bye  
