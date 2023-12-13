# Meeting Minutes 2023-12-13

(16:59) &lt;stenger&gt;Hi  
(16:59) &lt;StephanR&gt;Hi  
(17:00) &lt;StephanR&gt;https://meet.google.com/iyw-fdju-hgx  
(17:00) &lt;tfr&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:03) &lt;tfr&gt;What is on our agenda for today?  
(17:04) &lt;tfr&gt;outcome of the deegree code sprint  
(17:04) &lt;StephanR&gt;It would be nice if we could have a short look at https://github.com/deegree/deegree3/issues/1618  
(17:04) &lt;log-bot&gt;deegree3#1618 Enhance configurability of WFS output format for defaults and CSV [TMC discussion,WFS,schema change]  
(17:04) &lt;log-bot&gt;deegree3#1618  stephanr opened this issue on 2023-12-13 15:02 * updated 2023-12-13 15:17 * 0 comments  
(17:04) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1582  
(17:04) &lt;log-bot&gt;deegree3#1582 Add support for Json output format to WMS GetFeatureInfo [feature,contributions welcome,funding welcome,WMS]  
(17:04) &lt;log-bot&gt;deegree3#1582  tfr42 opened this issue on 2023-10-13 09:46 * updated 2023-12-13 11:32 * 1 comments  
(17:05) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1615  
(17:05) &lt;log-bot&gt;deegree3#1615 Findings from ZAP Penetration Test of deegree Console [bug,TMC discussion,console,CVE]  
(17:05) &lt;log-bot&gt;deegree3#1615  PaulJade opened this issue on 2023-12-01 15:09 * updated 2023-12-01 15:49 * 0 comments  
(17:05) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1617  
(17:05) &lt;log-bot&gt;deegree3#1617 Parameterize SLF4J's logging statements [enhancement,core]  
(17:05) &lt;log-bot&gt;deegree3#1617  stephanr wants to merge 2 commits (339 files) from gritGmbH:enhancement/code-cleanup-slf4j-logging  
(17:05) &lt;log-bot&gt;deegree3#1617  build success at 2023-12-07 18:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1617/1/display/redirect  
(17:06) &lt;StephanR&gt;2FA on deegree technical account on github  
(17:06) &lt;stenger&gt;further pull requests  
(17:07) &lt;tfr&gt;Release build issue https://github.com/deegree/infrastructure/issues/87  
(17:08) &lt;tfr&gt;https://github.com/deegree/infrastructure/issues/88  
(17:09) &lt;tfr&gt;Anything else?  
(17:10) - copierrj joined  
(17:10) &lt;copierrj&gt;hi  
(17:10) &lt;StephanR&gt;Hi  
(17:10) &lt;StephanR&gt;https://meet.google.com/iyw-fdju-hgx  
(17:10) &lt;tfr&gt;hi  
(17:11) &lt;tfr&gt;Ok, then let's start  
(17:11) &lt;tfr&gt;First topic   
(17:11) &lt;tfr&gt;outcome of the deegree code sprint  
(17:14) &lt;tfr&gt;this is the e-mail to the mailing lists https://sourceforge.net/p/deegree/mailman/message/58712678/  
(17:14) &lt;tfr&gt;the wiki page with out outcome and report https://github.com/deegree/deegree3/wiki/CodeSprint_20231130_UPH  
(17:16) &lt;tfr&gt;the release 3.5.5 is published https://github.com/deegree/deegree3/releases  
(17:17) &lt;tfr&gt;Thank you again to all for participation and sponsors  
(17:17) &lt;tfr&gt;Next issue for discussion  
(17:17) &lt;StephanR&gt; https://github.com/deegree/deegree3/issues/1618  
(17:17) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1618  
(17:30) &lt;tfr&gt;Looks like a very good extension of deegree WFS capabilities to provide CSV output format.  
(17:30) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1582  
(17:30) &lt;log-bot&gt;deegree3#1582 Add support for Json output format to WMS GetFeatureInfo [feature,contributions welcome,funding welcome,WMS]  
(17:30) &lt;log-bot&gt;deegree3#1582  tfr42 opened this issue on 2023-10-13 09:46 * updated 2023-12-13 11:32 * 1 comments  
(17:34) &lt;tfr&gt;current configuration https://download.deegree.org/documentation/current/html/#anchor-featureinfo-configuration  
(17:38) &lt;tfr&gt;Ok, thanks for the feedback  
(17:39) &lt;tfr&gt;Next quick look on https://github.com/deegree/deegree3/issues/1616  
(17:39) &lt;log-bot&gt;deegree3#1616 Replace custom file format of encrypted console password by openssl format [enhancement,TMC discussion,console,Breaking]  
(17:39) &lt;log-bot&gt;deegree3#1616  tfr42 opened this issue on 2023-12-04 18:52 * updated 2023-12-06 20:06 * 0 comments  
(17:46) &lt;StephanR&gt;That is a good idear to change it for 3.6  
(17:51) &lt;tfr&gt;Current status of the preparation of deegree v3.6   
(17:51) &lt;tfr&gt;Changes regarding JAXB migration are already merged onto main  
(17:51) &lt;tfr&gt;Shall we upgrade main to version 3.6.0-SNAPSHOT?  
(17:52) &lt;copierrj&gt;+1  
(17:52) &lt;tfr&gt;+1  
(17:52) &lt;StephanR&gt;+1  
(17:52) &lt;stenger&gt;+1  
(17:52) &lt;tfr&gt;Thanks  
(17:52) &lt;tfr&gt;Shall we build with JDK 17 but compiler plugin configure to source/target 11 or 17?  
(17:54) &lt;tfr&gt;When JDK 17 is used then source/target is set to 17   
(17:55) &lt;tfr&gt;And a second profile with JDK 11 and source/target 11.  
(18:01) &lt;tfr&gt;deegree 3.6 shall be provided as JDK 11 and a JDK 17 runnable?  
(18:01) &lt;copierrj&gt;+1  
(18:01) &lt;tfr&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;stenger&gt;+1  
(18:05) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1617  
(18:05) &lt;log-bot&gt;deegree3#1617 Parameterize SLF4J's logging statements [enhancement,core]  
(18:05) &lt;log-bot&gt;deegree3#1617  stephanr wants to merge 2 commits (339 files) from gritGmbH:enhancement/code-cleanup-slf4j-logging  
(18:05) &lt;log-bot&gt;deegree3#1617  build success at 2023-12-07 18:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1617/1/display/redirect  
(18:05) &lt;tfr&gt;shall it go into main?  
(18:06) &lt;tfr&gt;for 3.6.0-SNAPSHOT?  
(18:06) &lt;copierrj&gt;+1  
(18:06) &lt;stenger&gt;+1  
(18:07) &lt;StephanR&gt;+1  
(18:07) &lt;tfr&gt;+1  
(18:08) &lt;tfr&gt;merged  
(18:10) &lt;StephanR&gt;i also added the part to the wiki page https://github.com/deegree/deegree3/wiki/Developer-Guidelines regarding parametrized logging  
(18:13) &lt;StephanR&gt;https://github.com/search?q=repo%3Adeegree%2Fdeegree3+printstacktrace&type=code&p=3  
(18:16) &lt;tfr&gt;So, shall we check the calender for the next meeting  
(18:17) &lt;copierrj&gt;10th of January 2024  
(18:17) &lt;stenger&gt;+1  
(18:17) &lt;tfr&gt;+1  
(18:17) &lt;StephanR&gt;+1  
(18:17) &lt;copierrj&gt;+1  
(18:20) &lt;tfr&gt;Thank you.   
(18:21) &lt;tfr&gt;See you next year  
(18:21) &lt;copierrj&gt;bye  
(18:21) &lt;stenger&gt;Bye  
