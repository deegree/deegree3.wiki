# Meeting Minutes 2025-02-05

(17:00) &lt;julianzz98&gt;Hello!  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/jqv-gpob-mda  
(17:06) - tfr42 quit (Ping timeout: 252 seconds)  
(17:07) &lt;StephanR&gt;Chatlog from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250122  
(17:07) &lt;StephanR&gt;Hello and welcome to our TMC meeting  
(17:08) - tfr42 joined  
(17:12) - tfr42 quit (Ping timeout: 252 seconds)  
(17:12) - tfr42 joined  
(17:13) - copierrj joined  
(17:13) &lt;copierrj&gt;hi  
(17:13) &lt;StephanR&gt;https://meet.google.com/jqv-gpob-mda  
(17:13) &lt;StephanR&gt;Hi  
(17:14) &lt;StephanR&gt;Topics for today?  
(17:15) &lt;tfr42&gt;Any open tasks from last meeting?  
(17:15) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250122  
(17:16) &lt;StephanR&gt;- Discuss targets for 3.6 described in https://github.com/deegree/deegree3/issues/1464  
(17:16) &lt;log-bot_&gt;deegree3#1464 Preparing next release version (deegree web services 3.6) [needs discussion,TMC discussion]  
(17:16) &lt;log-bot_&gt;deegree3#1464  tfr42 opened this issue on 2023-02-01 17:35 * updated 2025-01-23 15:55 * 12 comments  
(17:17) &lt;tfr42&gt;Last blocking issue for 3.6 was closed   
(17:18) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/1654  
(17:18) &lt;log-bot_&gt;deegree3#1654 CLOSED deegree admin console not fully functional after migration to Faces 4.0 [bug,blocks release,console]  
(17:18) &lt;log-bot_&gt;deegree3#1654  tfr42 opened this issue on 2024-02-25 09:54 * updated 2025-02-05 16:18 * 4 comments  
(17:24) &lt;tfr42&gt;Another issue we should talk is the release pipeline. I would like to enhance the stage for release by splitting up the steps for running the release maven plugin.  
(17:24) &lt;tfr42&gt;There is PR https://github.com/deegree/deegree-ogcapi/pull/143 for deegree ogcapi  
(17:24) &lt;log-bot_&gt;deegree-ogcapi#143 Split pipeline step for release prepare and release perform [build]  
(17:24) &lt;log-bot_&gt;deegree-ogcapi#143  tfr42 wants to merge 1 commits (1 files) from deegree:fix/improveReleasePipeline-71  
(17:24) &lt;log-bot_&gt;deegree-ogcapi#143  build success at 2025-02-05 14:49 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-143/1/display/redirect  
(17:28) &lt;copierrj&gt;+1  
(17:28) &lt;tfr42&gt;Shall we organize a code sprint in 2025?  
(17:29) &lt;StephanR&gt;+1  
(17:30) &lt;tfr42&gt;I prepared the report for our sponsor in https://github.com/deegree/deegree3/wiki/CodeSprint_20240606_BaseStack#outcome-and-report  
(17:31) &lt;tfr42&gt;I do propose to ask for funding in 2025 at OSGeo and FOSSGIS   
(17:31) &lt;tfr42&gt;And to organize a code sprint in May or June  
(17:32) &lt;copierrj&gt;+1  
(17:32) &lt;tfr42&gt;+1  
(17:32) &lt;StephanR&gt;+1  
(17:33) &lt;tfr42&gt;I will set up doodle poll.  
(17:35) &lt;tfr42&gt;Ok, then let's continue with the improvement for the release stage of our Jenkins pipeline  
(17:35) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/143  
(17:39) &lt;copierrj&gt;+1  
(17:40) &lt;julianzz98&gt;+1  
(17:40) &lt;StephanR&gt;+1  
(17:41) &lt;tfr42&gt;+1  
(17:43) &lt;StephanR&gt;merged  
(17:45) &lt;tfr42&gt;How to continue with 3.6 as the last blocking issue has been closed?   
(17:45) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1464  
(17:45) &lt;log-bot_&gt;deegree3#1464 Preparing next release version (deegree web services 3.6) [needs discussion,TMC discussion]  
(17:45) &lt;log-bot_&gt;deegree3#1464  tfr42 opened this issue on 2023-02-01 17:35 * updated 2025-01-23 15:55 * 12 comments  
(17:47) &lt;tfr42&gt;The following tasks for 3.6 are still open in issue #1464:  
(17:47) &lt;tfr42&gt;Migration of JAI to Eclipse ImageN #1628  
(17:47) &lt;tfr42&gt;Enhance documentation for logging configuration  #1251  
(17:47) &lt;tfr42&gt;Reevaluate the use of log4j within the deegree project #1248  
(17:47) &lt;tfr42&gt;Add module-info.java to all deegree modules  #934  
(17:47) &lt;tfr42&gt;Skinny deegree web service WAR #1320  
(17:47) &lt;tfr42&gt;Move maven module with documentation to root level #1436  
(17:47) &lt;tfr42&gt;Improved test setup for integration tests required  #1323  
(17:47) &lt;tfr42&gt;Replace deegree-compliance-tests by official and final OGC ETS #773  
(17:47) &lt;tfr42&gt;Update deegree documentation for upcoming 3.6 minor release #1543  
(17:48) &lt;julianzz98&gt;The last one "Update deegree documentation for upcoming 3.6 minor release" is almost done - only the update of the Logging Configurations is missing  
(17:49) &lt;tfr42&gt;I do propose to move #773 to 3.7  
(17:49) &lt;julianzz98&gt;matches with point "Enhance documentation for logging configuration" which is also missing still  
(17:51) &lt;tfr42&gt;#773 and #1323 will move to 3.7 milestone  
(17:51) &lt;copierrj&gt;+1  
(17:51) &lt;tfr42&gt;+1  
(17:51) &lt;StephanR&gt;+1  
(17:51) &lt;julianzz98&gt;+1  
(17:52) &lt;tfr42&gt;moved  
(17:57) &lt;copierrj&gt;https://projects.eclipse.org/projects/technology.imagen  
(18:01) &lt;StephanR&gt;And it seems like that there are other alternatives as well https://softwarerecs.stackexchange.com/questions/23304/java-open-source-imaging-library-as-a-substitute-to-the-jai  
(18:02) &lt;tfr42&gt;I do propose to move https://github.com/deegree/deegree3/issues/1628 to 3.7 milestone  
(18:02) &lt;log-bot_&gt;deegree3#1628 Migration of JAI to Eclipse ImageN [TMC discussion,contributions welcome,dependencies,core]  
(18:02) &lt;log-bot_&gt;deegree3#1628  tfr42 opened this issue on 2024-01-11 09:28 * updated 2025-02-05 17:01 * 3 comments  
(18:02) &lt;tfr42&gt;+1  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;julianzz98&gt;+1  
(18:04) &lt;StephanR&gt;I do propose to move Add module-info.java to all deegree modules #934 to 3.7 milestone  
(18:04) &lt;copierrj&gt;+1  
(18:04) &lt;julianzz98&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) &lt;tfr42&gt;+1  
(18:05) &lt;tfr42&gt;moved  
(18:10) &lt;tfr42&gt;I do propose to move Skinny deegree web service WAR #1320 to 3.7 milestone  
(18:10) &lt;tfr42&gt;+1  
(18:10) &lt;copierrj&gt;+`  
(18:10) &lt;julianzz98&gt;+1  
(18:10) &lt;copierrj&gt;+1  
(18:10) &lt;StephanR&gt;+1  
(18:11) &lt;tfr42&gt;moved  
(18:21) &lt;tfr42&gt;Regarding the configuration of log4j2 configuration file   
(18:21) &lt;tfr42&gt;https://logging.apache.org/log4j/2.x/manual/configuration.html  
(18:22) &lt;tfr42&gt;For issue https://github.com/deegree/deegree3/issues/1251 we need to check for an option if an external configuration file can be defined.  
(18:22) &lt;log-bot_&gt;deegree3#1251 Enhance documentation for logging configuration  [enhancement,documentation]  
(18:22) &lt;log-bot_&gt;deegree3#1251  tfr42 opened this issue on 2021-12-17 13:34 * updated 2021-12-22 14:49 * 1 comments  
(18:25) &lt;StephanR&gt;the dynamic part may be this here: https://logging.apache.org/log4j/2.x/manual/systemproperties.html#log4j2.configurationFile  
(18:30) - julianzz98 quit (Ping timeout: 240 seconds)  
(18:30) - julianzz98 joined  
(18:33) &lt;tfr42&gt;The configuration of the logging system is added to the documentation. The switch of the logging provider to something different to log4j2 is postponed to a future version  
(18:33) &lt;copierrj&gt;+1  
(18:33) &lt;julianzz98&gt;+1  
(18:33) &lt;tfr42&gt;+1  
(18:33) &lt;StephanR&gt;+1  
(18:33) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/1764  
(18:33) &lt;log-bot_&gt;deegree3#1764 Remove deprecated and unused functionalities in deegree console [documentation,console]  
(18:33) &lt;log-bot_&gt;deegree3#1764  julianzz98 opened this issue on 2024-11-18 20:17 * updated 2025-02-05 16:29 * 1 comments  
(18:38) &lt;tfr42&gt;One PR to merge into main for 3.6:  
(18:38) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1770  
(18:38) &lt;log-bot_&gt;deegree3#1770 Upgrade log4j.version to 2.24.3 [dependencies]  
(18:38) &lt;log-bot_&gt;deegree3#1770  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/upgradeLog4j  
(18:38) &lt;log-bot_&gt;deegree3#1770  build success at 2025-01-22 18:48 see https://buildserver.deegree.org/job/pull-request/job/PR-1770/2/display/redirect  
(18:39) &lt;tfr42&gt;+1  
(18:39) &lt;copierrj&gt;+1  
(18:39) &lt;julianzz98&gt;+1  
(18:39) &lt;StephanR&gt;+1  
(18:39) &lt;copierrj&gt;merged  
(18:40) &lt;tfr42&gt;Let's conclude the meeting for today  
(18:40) &lt;tfr42&gt;Next in 2 weeks?  
(18:40) &lt;StephanR&gt;+1  
(18:40) &lt;julianzz98&gt;+1, 19.02.25  
(18:40) &lt;tfr42&gt;2025-02-19 1700-1800 CET  
(18:40) &lt;copierrj&gt;+1  
(18:40) &lt;tfr42&gt;Cool   
(18:41) &lt;tfr42&gt;Thanks.   
(18:41) &lt;julianzz98&gt;bye!  
(18:41) &lt;tfr42&gt;Talk to you soon  
(18:41) &lt;copierrj&gt;bye  
(18:41) &lt;tfr42&gt;bye  
(18:41) &lt;StephanR&gt;bye  