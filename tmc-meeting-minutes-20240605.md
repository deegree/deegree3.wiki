# Meeting Minutes 2024-06-05 (Code Sprint BaseStack Dortmund - Day 1)

(11:49) - tfr42 quit (Remote host closed the connection)  
(11:49) - tfr42 joined  
(13:09) &lt;tfr42&gt;HI  
(13:09) &lt;StephanR&gt;Hi  
(13:10) - lyn joined  
(13:11) - lyn is now known as Guest5082  
(13:11) &lt;tfr42&gt;We have started to collect tasks for the code sprint in the new board  
(13:11) &lt;tfr42&gt;https://github.com/orgs/deegree/projects/6  
(13:13) - Guest5082 is now known as lyng  
(14:08) - tfr42 quit (Ping timeout: 268 seconds)  
(14:32) - tfr42 joined  
(14:35) &lt;StephanR&gt;My proposal to resolve the issues deegree3#1223, deegree3#1626 and deegree3#1676 is to create a new repository called deegree-archive and move the latest source files from the uncoupled directory into it.  
(14:35) &lt;StephanR&gt;And to be able to remove the uncoupled folder altogether, the deegree-jaxb-resolver also has to be moved to a separated repository deegree3#1692  
(14:35) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1223  
(14:35) &lt;log-bot_&gt;deegree3#1223 (Re)move of outdated tools modules  [TMC discussion,CI and build]  
(14:35) &lt;log-bot_&gt;deegree3#1223  tfr42 opened this issue on 2021-11-03 17:51 * updated 2024-01-10 09:16 * 1 comments  
(14:35) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1626  
(14:35) &lt;log-bot_&gt;deegree3#1626 (Re)move outdated WPS webapps [TMC discussion,modules]  
(14:35) &lt;log-bot_&gt;deegree3#1626  tfr42 opened this issue on 2024-01-10 09:19 * updated 2024-01-10 16:11 * 0 comments  
(14:35) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1676  
(14:35) &lt;log-bot_&gt;deegree3#1676 Remove uncoupled modules form source tree [TMC discussion,modules,core]  
(14:35) &lt;log-bot_&gt;deegree3#1676  stephanr opened this issue on 2024-04-10 15:33 * updated 2024-06-05 09:10 * 0 comments  
(14:35) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1692  
(14:35) &lt;log-bot_&gt;deegree3#1692 Move deegree-jaxb-resolver to an independent repository [TMC discussion,modules,core]  
(14:35) &lt;log-bot_&gt;deegree3#1692  stephanr opened this issue on 2024-06-05 12:07 * updated 2024-06-05 12:07 * 0 comments  
(14:37) &lt;StephanR&gt;Please vote for my proposal or give feedback  
(14:37) &lt;lyng&gt;+1  
(14:40) &lt;StephanR&gt;Change of repository name from deegree-archive to deegree-modules-archived  
(14:40) &lt;StephanR&gt;+1  
(14:40) &lt;tfr42&gt;+1 for deegree-modules-archived  
(14:41) &lt;lyng&gt;+1  
(15:33) - lyng quit (Quit: Client closed)  
(18:12) - tfr42 quit (Remote host closed the connection)  
(18:13) - tfr42 joined  
(18:16) - lyn joined  
(18:16) - lyn is now known as Guest5699  
(18:17) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1696  
(18:17) &lt;log-bot_&gt;deegree3#1696 Change SLF4J implementation of log4j2 to be compatible to SLF4J 2.x [bug,core]  
(18:17) &lt;log-bot_&gt;deegree3#1696  stephanr wants to merge 1 commits (10 files) from gritGmbH:enhancement/update-log4j  
(18:17) &lt;log-bot_&gt;deegree3#1696  build success at 2024-06-05 15:15 see https://buildserver.deegree.org/job/pull-request/job/PR-1696/1/display/redirect  
(18:18) &lt;tfr42&gt;+1  
(18:18) &lt;StephanR&gt;+1  
(18:18) - Guest5699 is now known as lyng  
(18:18) &lt;lyng&gt;+1  
(18:18) &lt;tfr42&gt;merged  
(18:18) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1695  
(18:18) &lt;log-bot_&gt;deegree3#1695 Fix deegree admin console: scan beans, implement serializable [console]  
(18:18) &lt;log-bot_&gt;deegree3#1695  lgoltz wants to merge 1 commits (20 files) from lat-lon:fix/deegreeAdminConsole-1654  
(18:18) &lt;log-bot_&gt;deegree3#1695  build success at 2024-06-05 15:15 see https://buildserver.deegree.org/job/pull-request/job/PR-1695/1/display/redirect  
(18:24) &lt;StephanR&gt;.springjavaformatconfig  
(18:43) &lt;StephanR&gt;+1  
(18:43) &lt;lyng&gt;+1  
(18:44) &lt;tfr42&gt;+1  
(18:44) &lt;StephanR&gt;merged  
(18:48) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1693  
(18:48) &lt;log-bot_&gt;deegree3#1693 Remove outdated modules from uncoupled, deegree-client and deegree-tools [enhancement,modules]  
(18:48) &lt;log-bot_&gt;deegree3#1693  stephanr wants to merge 4 commits (562 files) from gritGmbH:cleanup/uncoupled-and-wps-modules  
(18:48) &lt;log-bot_&gt;deegree3#1693  build success at 2024-06-05 13:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1693/1/display/redirect  
(19:01) &lt;lyng&gt;+1  
(19:01) &lt;StephanR&gt;+1  
(19:03) &lt;tfr42&gt;+1  
(19:04) &lt;tfr42&gt;merged  
(19:06) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1691  
(19:06) &lt;log-bot_&gt;deegree3#1691 Replace String.replaceAll and String.replaceFirst with precompiled java.util.regex.Pattern to speed up String replacements [enhancement,core]  
(19:06) &lt;log-bot_&gt;deegree3#1691  stephanr wants to merge 4 commits (20 files) from gritGmbH:enhancement/regexOptimization  
(19:06) &lt;log-bot_&gt;deegree3#1691  build success at 2024-06-05 11:50 see https://buildserver.deegree.org/job/pull-request/job/PR-1691/1/display/redirect  
(19:19) - stenger joined  
(19:34) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1691  
(19:34) &lt;log-bot_&gt;deegree3#1691 Replace String.replaceAll and String.replaceFirst with precompiled java.util.regex.Pattern to speed up String replacements [enhancement,core]  
(19:34) &lt;log-bot_&gt;deegree3#1691  stephanr wants to merge 4 commits (20 files) from gritGmbH:enhancement/regexOptimization  
(19:34) &lt;log-bot_&gt;deegree3#1691  build error at 2024-06-05 17:20 see https://buildserver.deegree.org/job/pull-request/job/PR-1691/2/display/redirect  
(19:34) &lt;lyng&gt;+1  
(19:34) &lt;tfr42&gt;+1  
(19:34) &lt;StephanR&gt;+1  
(19:34) &lt;stenger&gt;+1  
(19:34) &lt;tfr42&gt;merged  
(19:34) &lt;lyng&gt;https://github.com/deegree/deegree3/pull/1697  
(19:34) &lt;log-bot_&gt;deegree3#1697 fixed formatting  
(19:34) &lt;log-bot_&gt;deegree3#1697  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/formatting  
(19:37) &lt;StephanR&gt;+1  
(19:38) &lt;tfr42&gt;+1  
(19:38) &lt;stenger&gt;+1  
(19:38) &lt;lyng&gt;+1  
(19:38) &lt;StephanR&gt;merged  
(19:39) &lt;tfr42&gt;Thank you. That was it for the first day of the deegree community code sprint. See you tomorrow!  
(19:39) &lt;tfr42&gt;Bye  
(19:39) &lt;stenger&gt;Bye  
(19:39) &lt;StephanR&gt;Bye  
