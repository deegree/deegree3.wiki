# Meeting Minutes 2025-02-19

(17:00) &lt;julianzz98&gt;Hello  
(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;dstenger&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:02) &lt;tfr42&gt;Hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/xdv-nsvc-gud  
(17:07) &lt;StephanR&gt;Meeting minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250205  
(17:13) - copierrj joined  
(17:13) &lt;copierrj&gt;hi  
(17:13) &lt;StephanR&gt;Hi  
(17:13) &lt;StephanR&gt;https://meet.google.com/xdv-nsvc-gud  
(17:14) &lt;tfr42&gt;Hi and welcome  
(17:14) &lt;tfr42&gt;Let's get started  
(17:14) &lt;tfr42&gt;Meeting minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250205  
(17:15) &lt;tfr42&gt;Any open tasks from last meeting?  
(17:17) &lt;copierrj&gt;don't think so  
(17:17) &lt;tfr42&gt;Ok, then let's collect the topics for today.  
(17:17) &lt;tfr42&gt;What else beside open PR?  
(17:18) &lt;StephanR&gt;Logback PR (draft) https://github.com/deegree/deegree3/pull/1783  
(17:18) &lt;log-bot_&gt;deegree3#1783 DRAFT Change logging framwork to Logback an provide autoconfiguration [enhancement,in progress,TMC discussion,dependencies,breaking,core]  
(17:18) &lt;log-bot_&gt;deegree3#1783  stephanr wants to merge 5 commits (20 files) from gritGmbH:enhancement/logback-with-autoconfiguration  
(17:18) &lt;log-bot_&gt;deegree3#1783  build pending at 2025-02-19 14:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1783/display/redirect  
(17:18) &lt;tfr42&gt;Check the list of open issues if there is any open issue with regards to 3.6  
(17:19) &lt;tfr42&gt;List of open issues with lable blocking: https://github.com/deegree/deegree3/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22blocks%20release%22  
(17:21) &lt;tfr42&gt;List of open issues on milestone 3.6: https://github.com/deegree/deegree3/issues?q=is%3Aissue%20state%3Aopen%20%20milestone%3A3.6%20  
(17:22) &lt;tfr42&gt;Let's move https://github.com/deegree/deegree3/issues/1702 to 3.7  
(17:22) &lt;log-bot_&gt;deegree3#1702 Re-implement/migrate code to provide REST API based on Jersey  [enhancement,rest-api]  
(17:22) &lt;log-bot_&gt;deegree3#1702  tfr42 opened this issue on 2024-06-06 12:24 * updated 2025-01-23 16:06 * 0 comments  
(17:23) &lt;tfr42&gt;I propose to move this to 3.7 milestone  
(17:23) &lt;tfr42&gt;+1  
(17:24) &lt;copierrj&gt;+1  
(17:24) &lt;dstenger&gt;+1  
(17:24) &lt;julianzz98&gt;+1  
(17:24) &lt;StephanR&gt;+1  
(17:26) &lt;tfr42&gt;Issue https://github.com/deegree/deegree3/issues/1764 requires a test of the functionality and may be revert some changes to the documenation.  
(17:26) &lt;log-bot_&gt;deegree3#1764 Remove deprecated and unused functionalities in deegree console [documentation,console]  
(17:26) &lt;log-bot_&gt;deegree3#1764  julianzz98 opened this issue on 2024-11-18 20:17 * updated 2025-02-05 16:29 * 1 comments  
(17:27) &lt;julianzz98&gt;I will redo a test of the functionality and adjust the documentation  
(17:27) &lt;tfr42&gt;+1  
(17:28) &lt;copierrj&gt;+1  
(17:28) &lt;StephanR&gt;+1  
(17:29) &lt;tfr42&gt;I do propose to put https://github.com/deegree/deegree3/issues/1681 into the https://github.com/deegree/deegree3/wiki/Upgrading-deegree-webservices  
(17:29) &lt;log-bot_&gt;deegree3#1681 Possible Java 17 compatibility issue regarding it.geosolutions.imageio-ext dependencies [bug]  
(17:29) &lt;log-bot_&gt;deegree3#1681  copierrj opened this issue on 2024-04-24 15:38 * updated 2025-02-05 17:36 * 0 comments  
(17:30) &lt;copierrj&gt;+1  
(17:30) &lt;StephanR&gt;+1  
(17:30) &lt;tfr42&gt;+1  
(17:30) &lt;dstenger&gt;+1  
(17:31) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1436 is still to do  
(17:31) &lt;log-bot_&gt;deegree3#1436 Move maven module with documentation to root level [documentation,blocks release]  
(17:31) &lt;log-bot_&gt;deegree3#1436  tfr42 opened this issue on 2022-12-08 11:44 * updated 2025-02-05 17:07 * 0 comments  
(17:31) &lt;tfr42&gt;This open task is here to adjust the build to the new artifact id  
(17:32) &lt;tfr42&gt;Any volunteers?  
(17:32) &lt;tfr42&gt;I can give it a try  
(17:32) &lt;julianzz98&gt;that would be great +1  
(17:32) &lt;copierrj&gt;+1  
(17:33) &lt;tfr42&gt;Ok, then finally to issues regrading logging in deegree  
(17:33) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1782  
(17:33) &lt;log-bot_&gt;deegree3#1782 Enhance documentation for log4j configuration [documentation,blocks release]  
(17:33) &lt;log-bot_&gt;deegree3#1782  julianzz98 opened this issue on 2025-02-17 10:29 * updated 2025-02-18 15:53 * 0 comments  
(17:33) &lt;tfr42&gt;and  
(17:33) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1251  
(17:33) &lt;log-bot_&gt;deegree3#1251 Enhance documentation for logging configuration  [enhancement,documentation]  
(17:33) &lt;log-bot_&gt;deegree3#1251  tfr42 opened this issue on 2021-12-17 13:34 * updated 2025-02-05 19:47 * 2 comments  
(17:33) &lt;tfr42&gt;I do propose to look on the new PR provided by stephanR  
(17:33) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1783  
(17:33) &lt;log-bot_&gt;deegree3#1783 DRAFT Change logging framework to Logback and provide autoconfiguration [enhancement,in progress,TMC discussion,dependencies,breaking,core]  
(17:33) &lt;log-bot_&gt;deegree3#1783  stephanr wants to merge 5 commits (20 files) from gritGmbH:enhancement/logback-with-autoconfiguration  
(17:33) &lt;log-bot_&gt;deegree3#1783  build pending at 2025-02-19 14:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1783/display/redirect  
(17:40) &lt;StephanR&gt;Open questions for the pr are: default logging pattern/level/threshould, should file logging be enabled by default and how extensive should the documentation on logback xml-style should be ?  
(17:50) &lt;tfr42&gt;I do propose the logback configuration provided with the war file shall be ready-made. Default on info with less noise as possibel. But keeping the typical deegree startup log output.  
(17:50) &lt;tfr42&gt;Extended configuration shall be proveded with the documentation.  
(17:58) &lt;tfr42&gt;I appreciate this enhancement and would like to see this PR merged into 3.6. As it is not ready to be merged, is it feasible to get it ready soon? Is there any thing we can help on?  
(18:02) &lt;StephanR&gt;To summarize the TMC chat from today, the intention is to fllow the defaults of the spring framework and only set org.deegree=INFO and it would be niche if somebody is able to test on  tomcat with a regular war deployment.  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;tfr42&gt;+1  
(18:02) &lt;julianzz98&gt;+1  
(18:02) &lt;dstenger&gt;+1  
(18:03) &lt;julianzz98&gt;I could volunteer to test the implementation  
(18:03) &lt;copierrj&gt;+1  
(18:04) &lt;StephanR&gt;that would be great, thanks  
(18:04) &lt;tfr42&gt;Ok, then let's move on for some quick PR  
(18:06) &lt;tfr42&gt;This PR is upgrading smart-json for which a CVE was reported  
(18:06) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1781  
(18:06) &lt;log-bot_&gt;deegree3#1781 Upgraded dependency json-smart to v2.5.2 (3.6) [dependencies]  
(18:06) &lt;log-bot_&gt;deegree3#1781  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/upgradeJsonSmart-3.6  
(18:06) &lt;log-bot_&gt;deegree3#1781  build success at 2025-02-13 22:06 see https://buildserver.deegree.org/job/pull-request/job/PR-1781/1/display/redirect  
(18:06) &lt;copierrj&gt;+1  
(18:06) &lt;StephanR&gt;+1  
(18:06) &lt;tfr42&gt;+1  
(18:06) &lt;julianzz98&gt;+1  
(18:06) &lt;tfr42&gt;Same for 3.5 line with additional dependencies   
(18:06) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1780  
(18:06) &lt;log-bot_&gt;deegree3#1780 Upgraded dependencies: json-smart to v2.5.2, postgresql to v42.7.5 (3.5) [dependencies]  
(18:06) &lt;log-bot_&gt;deegree3#1780  tfr42 wants to merge 6 commits (1 files) from lat-lon:fix/ugradeJsonSmart-3.5  
(18:06) &lt;log-bot_&gt;deegree3#1780  build pending at 2025-02-19 16:47 see https://buildserver.deegree.org/job/pull-request/job/PR-1780/display/redirect  
(18:07) &lt;copierrj&gt;merged  
(18:07) &lt;copierrj&gt;1780 includes other dependencies  
(18:09) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1779  
(18:09) &lt;log-bot_&gt;deegree3#1779 Upgrades dependencies commons-codec to 1.17.2 and postgresql to 42.7.5 (3.6) [dependencies]  
(18:09) &lt;log-bot_&gt;deegree3#1779  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/upgradePlugingsAndDependencies-XPLANBOX-3436  
(18:09) &lt;log-bot_&gt;deegree3#1779  build success at 2025-02-06 10:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1779/1/display/redirect  
(18:09) &lt;tfr42&gt;+1  
(18:10) &lt;StephanR&gt;+1  
(18:10) &lt;dstenger&gt;+1  
(18:10) &lt;copierrj&gt;+1  
(18:10) &lt;copierrj&gt;merged  
(18:12) &lt;tfr42&gt;Since the plugin is not bound to the standard maven build life cycle we can also merge the PR #1780  
(18:13) &lt;copierrj&gt;+1  
(18:13) &lt;StephanR&gt;+1 (#1780)  
(18:13) &lt;dstenger&gt;+1  
(18:13) &lt;julianzz98&gt;+1  
(18:13) &lt;copierrj&gt;merged  
(18:13) &lt;tfr42&gt;The upgrade of the plugin   
(18:13) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1784  
(18:13) &lt;log-bot_&gt;deegree3#1784 Upgraded OWASP maven plugin to v12.1.0 [CI and build]  
(18:13) &lt;log-bot_&gt;deegree3#1784  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/upgradeOwaspPlugin-12.1.0  
(18:13) &lt;log-bot_&gt;deegree3#1784  build pending at 2025-02-19 17:00 see https://buildserver.deegree.org/job/pull-request/job/PR-1784/1/display/redirect  
(18:17) &lt;copierrj&gt;+1  
(18:17) &lt;StephanR&gt;+1  
(18:17) &lt;tfr42&gt;+1  
(18:17) &lt;dstenger&gt;+1  
(18:17) &lt;copierrj&gt;merge  
(18:17) &lt;copierrj&gt;d  
(18:17) &lt;tfr42&gt;And finally for ogcapi  
(18:17) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/144  
(18:17) &lt;log-bot_&gt;deegree-ogcapi#144 Upgraded dependencies for deegree and swagger to latest bugfix version [dependencies]  
(18:17) &lt;log-bot_&gt;deegree-ogcapi#144  tfr42 wants to merge 2 commits (1 files) from lat-lon:fix/upgradeDeegreeDependency-71  
(18:17) &lt;log-bot_&gt;deegree-ogcapi#144  build success at 2025-02-19 17:00 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-144/2/display/redirect  
(18:18) &lt;copierrj&gt;+1  
(18:18) &lt;StephanR&gt;+1  
(18:18) &lt;tfr42&gt;+1  
(18:18) &lt;dstenger&gt;+1  
(18:19) &lt;copierrj&gt;merged  
(18:19) &lt;tfr42&gt;I do propose to build bug fix version 3.5.11 including the upgraded dependenvies  
(18:19) &lt;copierrj&gt;+1  
(18:19) &lt;StephanR&gt;+1  
(18:19) &lt;dstenger&gt;+1  
(18:20) &lt;julianzz98&gt;+1  
(18:20) &lt;tfr42&gt;+1  
(18:20) &lt;tfr42&gt;I will schedule the release job.  
(18:22) &lt;dstenger&gt;Let's talk about this pull request next week: https://github.com/deegree/deegree3/pull/1732  
(18:22) &lt;log-bot_&gt;deegree3#1732 Enhance bbox requests without geometry property to consider all geometry properties (3.6) [enhancement,needs discussion]  
(18:22) &lt;log-bot_&gt;deegree3#1732  lgoltz wants to merge 1 commits (13 files) from lat-lon:feature/multipleGeomProperties-9885-32-3.6  
(18:22) &lt;log-bot_&gt;deegree3#1732  build success at 2025-02-05 18:59 see https://buildserver.deegree.org/job/pull-request/job/PR-1732/13/display/redirect  
(18:25) &lt;tfr42&gt;When do we meet next?  
(18:25) &lt;tfr42&gt;As usual in 14 days?  
(18:25) &lt;StephanR&gt;+1  
(18:28) &lt;tfr42&gt;2025-03-12 17:00-18:00 CEt  
(18:28) &lt;copierrj&gt;+1  
(18:28) &lt;dstenger&gt;+1  
(18:28) &lt;tfr42&gt;+1  
(18:28) &lt;StephanR&gt;+1  
(18:28) &lt;julianzz98&gt;+1  
(18:29) &lt;tfr42&gt;Reminder: This is one week later than our regular schedule!  
(18:29) &lt;copierrj&gt;bye  
(18:29) &lt;tfr42&gt;See you in 3 weeks  
(18:29) &lt;tfr42&gt;bye  
(18:29) &lt;StephanR&gt;bye  
(18:29) &lt;dstenger&gt;Bye  
