# Meeting Minutes 2024-01-10

(17:07) &lt;StephanR&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20231213  
(17:11) - copierrj joined  
(17:11) &lt;copierrj&gt;hi  
(17:11) &lt;StephanR&gt;Hi  
(17:11) &lt;tfr&gt;hi  
(17:11) &lt;StephanR&gt;https://meet.google.com/esf-junw-irj  
(17:14) &lt;tfr&gt;Topics for today  
(17:14) &lt;tfr&gt;status of mailing lists on sourceforge  
(17:15) &lt;tfr&gt;OGSeo Budget for 2024  
(17:15) &lt;tfr&gt;preparation for 3.6 version  
(17:15) &lt;tfr&gt;PR   
(17:15) &lt;tfr&gt;anything else?  
(17:16) &lt;StephanR&gt;deegree3 issue (buffer issue)  
(17:16) - stenger joined  
(17:16) &lt;stenger&gt;Hi  
(17:16) &lt;StephanR&gt;Hi  
(17:16) &lt;tfr&gt;hi  
(17:16) &lt;StephanR&gt;https://meet.google.com/esf-junw-irj  
(17:17) &lt;StephanR&gt;buffer related pr https://github.com/deegree/deegree3/pull/1619  
(17:17) &lt;log-bot&gt;deegree3#1619 Fix buffer issue when response buffering is active and a short results [bug,WFS,core]  
(17:17) &lt;log-bot&gt;deegree3#1619  stephanr wants to merge 1 commits (2 files) from gritGmbH:bugfix/responsbuffer-print-writer-flush-issue  
(17:17) &lt;log-bot&gt;deegree3#1619  build success at 2023-12-15 14:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1619/1/display/redirect  
(17:21) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1621  
(17:21) &lt;log-bot&gt;deegree3#1621 Set maven version to 3.6.0-SNAPSHOT on main branch [ready,CI and build,modules]  
(17:21) &lt;log-bot&gt;deegree3#1621  tfr42 wants to merge 2 commits (116 files) from lat-lon:upgradePomTo_3.6-1464  
(17:21) &lt;log-bot&gt;deegree3#1621  build success at 2024-01-08 19:40 see https://buildserver.deegree.org/job/pull-request/job/PR-1621/3/display/redirect  
(17:21) &lt;tfr&gt;Looks good that this PR geos into 3.6 line  
(17:22) &lt;tfr&gt;Ok, before we start  
(17:22) &lt;tfr&gt;a short update on the other topics  
(17:22) &lt;tfr&gt;mailing lists  
(17:24) &lt;tfr&gt;are running and the sourceforge mail list archive is showing posts in 2024. The issue was resolved by sourceforge team very quickly  
(17:26) &lt;tfr&gt;Just for our information, the OSGeo has set up a discourse service  
(17:26) &lt;tfr&gt;OSgeo is setting up discourse as a mailing list option under discourse.osgeo.org.  
(17:27) &lt;tfr&gt;The OSGeo budget 2024 has been filed and added to the OSGeo wiki. More information in https://github.com/deegree/deegree3/wiki/deegree-budget-2024  
(17:29) &lt;stenger&gt;Next topic: FOSS4G Europe 2024  
(17:30) &lt;stenger&gt;https://2024.europe.foss4g.org/  
(17:30) &lt;stenger&gt;01-07 July 2024 Tartu  
(17:30) &lt;tfr&gt;We have asked for founding Travel and accommodation budget for presenting deegree at conferences:   
(17:34) &lt;stenger&gt;I will submit a deegree talk about the current developments of the deegree project.  
(17:34) &lt;tfr&gt;+1  
(17:34) &lt;StephanR&gt;+1  
(17:35) &lt;tfr&gt;Next topic  
(17:35) &lt;tfr&gt;preparation for 3.6 version  
(17:35) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1621  
(17:35) &lt;StephanR&gt;+1  
(17:35) &lt;tfr&gt;+1  
(17:35) &lt;copierrj&gt;+1  
(17:35) &lt;stenger&gt;+1  
(17:36) &lt;StephanR&gt;merged  
(17:36) &lt;tfr&gt;Short discussion on issue https://github.com/deegree/deegree3/issues/1624  
(17:36) &lt;log-bot&gt;deegree3#1624 Reflections not longer maintained, needs to be removed or replaced [TMC discussion,dependencies,core]  
(17:36) &lt;log-bot&gt;deegree3#1624  tfr42 opened this issue on 2024-01-09 17:52 * updated 2024-01-10 15:33 * 3 comments  
(17:46) &lt;tfr&gt;The proposal is to keep the module information retrieved from the deegree modules (jar) using ServiceLoader. Comments are welcome in issue https://github.com/deegree/deegree3/issues/1624  
(17:46) &lt;copierrj&gt;+1  
(17:46) &lt;tfr&gt;+1  
(17:46) &lt;StephanR&gt;+1  
(17:46) &lt;stenger&gt;+1  
(17:47) &lt;tfr&gt;Next issue https://github.com/deegree/deegree3/issues/1386  
(17:47) &lt;log-bot&gt;deegree3#1386 Replace @Tool annotations and remove outdated tools [TMC discussion,tools]  
(17:47) &lt;log-bot&gt;deegree3#1386  lgoltz opened this issue on 2022-09-17 16:35 * updated 2024-01-10 15:37 * 1 comments  
(17:52) &lt;tfr&gt;Shall we keep the annotation @Tool?   
(17:52) &lt;tfr&gt;+1 (yes)  
(17:52) &lt;copierrj&gt;+1  
(17:52) &lt;StephanR&gt;+1  
(17:52) &lt;stenger&gt;+1  
(17:52) &lt;tfr&gt;Comments are welcome to be added in the issue  
(17:53) &lt;tfr&gt;To get rid of outed tools is also an option to consider  
(17:54) &lt;stenger&gt;+1  
(17:54) &lt;tfr&gt;+1  
(17:54) &lt;StephanR&gt;0  
(17:54) &lt;tfr&gt;Next  
(17:54) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1625  
(17:54) &lt;log-bot&gt;deegree3#1625 Upgrade to commons-fileupload2-jakarta-servlet6 required [TMC discussion,console,dependencies,core]  
(17:54) &lt;log-bot&gt;deegree3#1625  tfr42 opened this issue on 2024-01-09 18:26 * updated 2024-01-09 18:26 * 1 comments  
(17:58) &lt;tfr&gt;The proposal is to keep the commons-fileupload library and not to migrate it to a new API  
(17:58) &lt;tfr&gt;+1  
(18:00) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1626  
(18:00) &lt;log-bot&gt;deegree3#1626 (Re)move outdated WPS webapps [TMC discussion,modules]  
(18:00) &lt;log-bot&gt;deegree3#1626  tfr42 opened this issue on 2024-01-10 09:19 * updated 2024-01-10 16:11 * 0 comments  
(18:01) &lt;StephanR&gt;regarding commons-fileupload: +1 (use the easier migration way either use commons-fileupload2 or jakarta ee 10)  
(18:01) &lt;tfr&gt;The proposal is to move the modules to the uncoupled/unmainted   
(18:02) &lt;tfr&gt;+1  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;stenger&gt;+1  
(18:02) &lt;StephanR&gt;+1 (i do not kown anyone using it)  
(18:03) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1619  
(18:03) &lt;log-bot&gt;deegree3#1619 Fix buffer issue when response buffering is active and a short results [bug,WFS,core]  
(18:03) &lt;log-bot&gt;deegree3#1619  stephanr wants to merge 1 commits (2 files) from gritGmbH:bugfix/responsbuffer-print-writer-flush-issue  
(18:03) &lt;log-bot&gt;deegree3#1619  build success at 2023-12-15 14:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1619/1/display/redirect  
(18:03) &lt;StephanR&gt;+1  
(18:03) &lt;copierrj&gt;+1  
(18:04) &lt;stenger&gt;+1  
(18:05) &lt;tfr&gt;+1 merged  
(18:06) &lt;tfr&gt;Next TMC meeting in 2 weeks?  
(18:06) &lt;copierrj&gt;24th of January 2024  
(18:06) &lt;tfr&gt;+1  
(18:07) &lt;StephanR&gt;+1  
(18:07) &lt;stenger&gt;+1  
(18:07) &lt;copierrj&gt;17:00h CET  
(18:07) &lt;copierrj&gt;+1  
(18:07) &lt;tfr&gt;+1  
(18:11) &lt;tfr&gt;Thanks  
(18:11) &lt;tfr&gt;bye bye  
(18:11) &lt;StephanR&gt;bye  
