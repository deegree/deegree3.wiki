# Meeting Minutes 2024-06-05 (Code Sprint BaseStack Dortmund - Day 2)

(09:51) &lt;tfr42&gt; Hi and welcome back to the second day of the deegree communit code sprint.  
(10:34) &lt;StephanR&gt; Hi  
(10:35) &lt;StephanR&gt; After the JSF fix was applied, locally WELD throws a warning WELD-001414: Bean name is ambiguous. Name createSqlConnectionBean resolves to beans: [Managed Bean [class org.deegree.console.connection.sql.CreateSqlConnect  
onBean] with qualifiers [@Default @Any @Named], Managed Bean [class org.deegree.console.connection.sql.CreateSqlConnectionBean] with qualifiers [@Default @Any @Named]]  
(11:16) &lt;copierrj&gt; hi  
(14:43) &lt;tfr42&gt; There is a question from a user  
(14:43) &lt;tfr42&gt; https://github.com/deegree/deegree3/issues/1698  
(14:43) &lt;log-bot_&gt; deegree3#1698 Question: How to define outputFormat parameter for WFS at operation level? [question]  
(14:43) &lt;log-bot_&gt; deegree3#1698  Kate-Lyndegaard opened this issue on 2024-06-06 10:20 * updated 2024-06-06 12:10 * 0 comments  
(14:44) &lt;tfr42&gt; Any volunteer to answer....?  
(14:59) &lt;stenger&gt; I posted a comment in the issue to clarify if we are understanding her problem correctly.  
(15:54) &lt;lyng&gt; https://github.com/deegree/deegree3/pull/1417  
(15:54) &lt;log-bot_&gt; deegree3#1417 Register True-Type fonts at workspace startup [enhancement,TMC discussion,WMS,workspace]  
(15:54) &lt;log-bot_&gt; deegree3#1417  stephanr wants to merge 4 commits (7 files) from gritGmbH:enhancement/add-font-loader  
(15:54) &lt;log-bot_&gt; deegree3#1417  build error at 2024-06-06 11:20 see https://buildserver.deegree.org/job/pull-request/job/PR-1417/72/display/redirect  
(16:04) &lt;StephanR&gt; postponed, i will check and fix the test issue  
(16:15) &lt;tfr42&gt; Regarding the e-mail the TMC members have received on 2024-05-27 by a Germany deegree user please see my answer (translated into English):  
(16:16) &lt;tfr42&gt; Hello ....  
(16:16) &lt;tfr42&gt; Your message reached me as one of the TMC members of the open source project deegree via the group mailbox tmc@deegree.org. How does your request relate to the OSGeo project deegree - https://www.deegree.org/ and how can  
e help you?  
(16:16) &lt;tfr42&gt; Kind regards  
(16:16) &lt;tfr42&gt; Torsten Friebe  
(16:16) &lt;StephanR&gt; :)  
(16:17) &lt;tfr42&gt; The user is asking for support of "EPSG:4647".  
(16:32) &lt;tfr42&gt; Next merging session in 10 minutes  
(16:32) &lt;tfr42&gt; Please prepare your pull requests ....  
(16:44) &lt;tfr42&gt; Ok, next merging session  
(16:44) &lt;tfr42&gt; Any PR ready to integrate?  
(16:45) &lt;StephanR&gt; https://github.com/deegree/deegree3/pull/1417  
(16:45) &lt;log-bot_&gt; deegree3#1417 Register True-Type fonts at workspace startup [enhancement,TMC discussion,WMS,workspace]  
(16:45) &lt;log-bot_&gt; deegree3#1417  stephanr wants to merge 5 commits (7 files) from gritGmbH:enhancement/add-font-loader  
(16:45) &lt;log-bot_&gt; deegree3#1417  build success at 2024-06-06 14:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1417/73/display/redirect  
(16:47) &lt;copierrj&gt; +1  
(16:47) &lt;StephanR&gt; +1  
(16:51) &lt;tfr42&gt; +1  
(16:51) &lt;stenger&gt; +1  
(16:53) &lt;StephanR&gt; added the missing parameter to line https://github.com/deegree/deegree3/pull/1417/files#diff-a9acd0c1d4b45a52aea2103ca179cbdcb7fa8fcd060be19b836f1be727ef86dbR119  
(16:55) &lt;tfr42&gt; +1  
(16:55) &lt;lyng&gt; +1  
(16:55) &lt;StephanR&gt; +1  
(16:56) &lt;tfr42&gt; The PR will be merged with the amendment.  
(17:00) &lt;tfr42&gt; merged  
(17:01) &lt;StephanR&gt; https://github.com/deegree/deegree3/pull/1596  
(17:01) &lt;log-bot_&gt; deegree3#1596 NOT-MERGEABLE Move deegree webservices handbook  [documentation]  
(17:01) &lt;log-bot_&gt; deegree3#1596  lgoltz wants to merge 2 commits (205 files) from lat-lon:move_deegree-webservices-handbook-1436  
(17:01) &lt;log-bot_&gt; deegree3#1596  build success at 2024-06-06 14:17 see https://buildserver.deegree.org/job/pull-request/job/PR-1596/12/display/redirect  
(17:02) &lt;stenger&gt; +1  
(17:03) &lt;tfr42&gt; +1  
(17:04) &lt;copierrj&gt; +1  
(17:04) &lt;StephanR&gt; +1  
(17:05) &lt;tfr42&gt; merged  
(17:05) &lt;tfr42&gt; Reminder: we have to apply changes to the build jobs publishing the handbook on the webserver since the module name changed.  
(17:05) &lt;lyn&gt; +1  
(17:05) &lt;copierrj&gt; FYI: https://github.com/copierrj/deegree-docker-compose  
(17:06) &lt;copierrj&gt; i created a simple docker-compose.yaml to easily test deegree  
(17:06) &lt;StephanR&gt; cool  
(17:06) &lt;StephanR&gt; https://github.com/deegree/deegree3/pull/1694  
(17:06) &lt;log-bot_&gt; deegree3#1694 Upgrading dependencies for Spring Framework, Apache Log4j2 and PostgreSQL driver to latest bugfix version [dependencies]  
(17:06) &lt;log-bot_&gt; deegree3#1694  tfr42 wants to merge 1 commits (1 files) from tfr42:fix/dependencies-3.5  
(17:06) &lt;log-bot_&gt; deegree3#1694  build success at 2024-06-05 13:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1694/1/display/redirect  
(17:06) &lt;copierrj&gt; +1  
(17:06) &lt;StephanR&gt; +1  
(17:06) &lt;tfr42&gt; +1  
(17:06) &lt;Guest7284&gt; +1  
(17:07) &lt;StephanR&gt; merged  
(17:07) &lt;stenger&gt; +1  
(17:09) &lt;copierrj&gt; needs careful review / testing: https://github.com/deegree/deegree3/pull/1703  
(17:09) &lt;log-bot_&gt; deegree3#1703 Console fixes  
(17:09) &lt;log-bot_&gt; deegree3#1703  copierrj wants to merge 4 commits (11 files) from copierrj:console_fixes  
