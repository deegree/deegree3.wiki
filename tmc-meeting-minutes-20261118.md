# TMC Meeting Minutes 2026-11-18

(17:00) - You are now in #deegree  
(17:00) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at https://www.deegree.org and our wiki at https://github.com/deegree/deegree3/wiki with lots of extra info. Check out a running system at https://www.deegree.org/demo/ and follow us on twitter @deegree_org.  
(17:00) - Topic was set by StephanR in 03.12.2022 at 10:54:41  
(17:00) - https://www.deegree.org (#deegree)  
(17:00) &lt;dstenger&gt;Hi  
(17:01) &lt;julianzz98&gt;hi  
(17:01) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/qov-yoye-idz  
(17:08) &lt;tfr42&gt;Hi  
(17:09) - jmckenna joined  
(17:10) - copierrj joined  
(17:10) &lt;copierrj&gt;hi  
(17:10) &lt;StephanR&gt;Hi  
(17:10) &lt;StephanR&gt;https://meet.google.com/qov-yoye-idz  
(17:11) - copierrj50 joined  
(17:15) &lt;tfr42&gt;What is on our agenda for today?  
(17:15) - copierrj quit (Ping timeout: 246 seconds)  
(17:15) &lt;tfr42&gt;Chat log from last meeting:  
(17:16) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20261028  
(17:16) &lt;tfr42&gt;Any open tasks from last meeting?  
(17:16) - copierrj50 quit (Ping timeout: 246 seconds)  
(17:17) - copierrj joined  
(17:17) &lt;tfr42&gt;Nothing left  
(17:17) &lt;dstenger&gt;I don't see any open tasks  
(17:17) &lt;tfr42&gt;Topics for today  
(17:17) &lt;tfr42&gt;new security advisories  
(17:17) &lt;tfr42&gt;code sprint  
(17:18) &lt;StephanR&gt;- PR for regression  
(17:18) &lt;tfr42&gt;Ok, then let's start  
(17:18) &lt;tfr42&gt;Qucik last information about the code sprint in Essen  
(17:18) &lt;tfr42&gt;Wed, 25 Nov – Seminar Room 304, full day, starting at 10:00 a.m.  
(17:18) &lt;tfr42&gt;Thu, 26 Nov – Seminar Room 104, full day, starting at 9:00 a.m.  
(17:18) &lt;tfr42&gt;Fri, 27 Nov – Seminar Room 104, half day, starting at 9:00 a.m.  
(17:20) &lt;tfr42&gt;more information in the wiki https://github.com/deegree/deegree3/wiki/CodeSprint_20261125_UPH  
(17:26) - copierrj44 joined  
(17:26) &lt;tfr42&gt;Let's have a look on the 3 new security advisories:  
(17:26) &lt;tfr42&gt;https://github.com/deegree/deegree3/security/advisories  
(17:26) - copierrj quit (Ping timeout: 256 seconds)  
(17:37) - copierrj joined  
(17:38) - copierrj44 quit (Ping timeout: 240 seconds)  
(17:46) - copierrj quit (Ping timeout: 250 seconds)  
(17:53) &lt;tfr42&gt;All advisories have been moved to draft. The outcome of our discussion is that is needs more time to review and discuss possible solutions.  
(17:54) - copierrj joined  
(17:55) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/2012  
(17:55) &lt;log-bot&gt;deegree3#2012 Fixed regression in bounding box cache with empty entries and added unit test to test cache operations [bug]  
(17:55) &lt;log-bot&gt;deegree3#2012  stephanr wants to merge 1 commits (4 files) from gritGmbH:bugfix/fix-bboxcacheproperties-add-tests  
(17:55) &lt;log-bot&gt;deegree3#2012  build success at 2026-11-05 15:19 see https://buildserver.deegree.org/job/pull-request/job/PR-2012/1/display/redirect  
(17:57) &lt;copierrj&gt;+1  
(17:57) &lt;StephanR&gt;+1  
(17:57) &lt;julianzz98&gt;+1  
(17:57) &lt;tfr42&gt;+1  
(17:57) &lt;dstenger&gt;+1  
(17:58) &lt;copierrj&gt;emrged  
(17:58) &lt;copierrj&gt;*merged  
(18:00) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/2011  
(18:00) &lt;log-bot&gt;deegree3#2011 NOT-MERGEABLE Updating dependencies to latest bug fix version [dependencies]  
(18:00) &lt;log-bot&gt;deegree3#2011  lgoltz wants to merge 2 commits (1 files) from lat-lon:fix/upgradePostgresqlPrimefacesJakartaFaces  
(18:00) &lt;log-bot&gt;deegree3#2011  build success at 2026-11-07 15:43 see https://buildserver.deegree.org/job/pull-request/job/PR-2011/2/display/redirect  
(18:01) &lt;StephanR&gt;+1  
(18:01) &lt;tfr42&gt;+1  
(18:01) &lt;dstenger&gt;+1  
(18:01) &lt;copierrj&gt;+1  
(18:01) &lt;julianzz98&gt;+1  
(18:01) &lt;copierrj&gt;merged  
(18:01) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/2015  
(18:01) &lt;log-bot&gt;deegree3#2015 Upgraded to gdal version 3.13.0 [dependencies]  
(18:01) &lt;log-bot&gt;deegree3#2015  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/upgradeGdal-3.13.0  
(18:01) &lt;log-bot&gt;deegree3#2015  build success at 2026-11-12 21:37 see https://buildserver.deegree.org/job/pull-request/job/PR-2015/1/display/redirect  
(18:02) &lt;dstenger&gt;https://download.deegree.org/documentation/3.6.14/html/#_connecting_gdal_and_deegree  
(18:02) &lt;copierrj&gt;+1  
(18:03) &lt;dstenger&gt;+1  
(18:04) &lt;tfr42&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:05) &lt;julianzz98&gt;+1  
(18:06) &lt;tfr42&gt;documentation updated to 3.13.0  
(18:06) &lt;StephanR&gt;+1 aproved  
(18:06) &lt;copierrj&gt;merged  
(18:07) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/2019  
(18:07) &lt;log-bot&gt;deegree3#2019 Upgraded postgis-jdbc to version 2025.1.1 [dependencies]  
(18:07) &lt;log-bot&gt;deegree3#2019  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/upgradePostgis-2025.1.1  
(18:10) &lt;StephanR&gt;0 should we postpone this?  
(18:10) &lt;tfr42&gt;yes, let's wait for Jenkins to build it  
(18:10) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/2018  
(18:10) &lt;log-bot&gt;deegree3#2018 Fixed the config of the enforcer maven plugin to exclude commons-logging artefacts [CI and build]  
(18:10) &lt;log-bot&gt;deegree3#2018  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/enforcerPlugin  
(18:10) &lt;log-bot&gt;deegree3#2018  build success at 2026-11-18 15:41 see https://buildserver.deegree.org/job/pull-request/job/PR-2018/1/display/redirect  
(18:11) &lt;copierrj&gt;+1  
(18:12) &lt;tfr42&gt;+1  
(18:14) &lt;StephanR&gt;+1  
(18:14) &lt;StephanR&gt;documentation https://maven.apache.org/enforcer/enforcer-rules/bannedDependencies.html  
(18:14) &lt;dstenger&gt;+1  
(18:15) &lt;julianzz98&gt;+1  
(18:15) &lt;copierrj&gt;merged  
(18:17) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/2016  
(18:17) &lt;log-bot&gt;deegree3#2016 Added dependabot.yml for automatic updates of Maven POM and GitHub actions [CI and build]  
(18:17) &lt;log-bot&gt;deegree3#2016  tfr42 wants to merge 1 commits (1 files) from deegree:tfr42-patch-dependabot-YAML  
(18:17) &lt;log-bot&gt;deegree3#2016  build error at 2026-11-18 17:15 see https://buildserver.deegree.org/job/pull-request/job/PR-2016/2/display/redirect  
(18:23) &lt;dstenger&gt;+1  
(18:24) - julianzz98 quit (Ping timeout: 248 seconds)  
(18:28) - julianzz98 joined  
(18:30) &lt;StephanR&gt;+1 no strong opinion, would suggest to review next week and optimize  
(18:30) &lt;julianzz98&gt;+1  
(18:30) - copierrj quit (Ping timeout: 247 seconds)  
(18:30) &lt;tfr42&gt;+1 and optimize it next week  
(18:33) &lt;StephanR&gt;merged  
(18:33) - copierrj joined  
(18:33) &lt;tfr42&gt;Shall we prepare a bugfix release 3.6.15?  
(18:33) &lt;copierrj&gt;+1  
(18:33) &lt;StephanR&gt;+1  
(18:33) &lt;tfr42&gt;+1  
(18:33) &lt;dstenger&gt;+1  
(18:37) &lt;tfr42&gt;Ok, I will prepare the bugfix release  
(18:37) &lt;tfr42&gt;Next meeting is in person at the UPH in Essen, https://github.com/deegree/deegree3/wiki/CodeSprint_20261125_UPH  
(18:37) &lt;dstenger&gt;See you in Essen  
(18:38) &lt;copierrj&gt;bye  
(18:38) &lt;tfr42&gt;bye  
(18:38) - julianzz31 joined  
(18:38) &lt;julianzz31&gt;+1  
(18:38) &lt;julianzz31&gt;bye  
(18:38) - copierrj quit (Quit: Client closed)  
(18:39) &lt;dstenger&gt;Bye  
(18:39) - dstenger quit (Quit: Client closed)  
