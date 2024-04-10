# Meeting Minutes 2024-04-10

(17:02) &lt;copierrj&gt;hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/aft-zhem-fyp  
(17:04) &lt;copierrj&gt;agenda?  
(17:05) &lt;tfr42&gt;Chat log from last meeting  
(17:05) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240327  
(17:05) &lt;tfr42&gt;any open tasks?  
(17:05) &lt;StephanR&gt;- CodeSprint  
(17:06) &lt;StephanR&gt;- Security Pull Request for deegree3 repo  
(17:06) &lt;stenger&gt;Reference implemenation renewal  
(17:06) &lt;StephanR&gt;Pull requests  
(17:06) &lt;stenger&gt;PRs of deegree-workspaces  
(17:07) &lt;tfr&gt;- Status of releases 3.4, 3.5 and 3.6 on website  
(17:08) &lt;tfr&gt;Anything else?  
(17:08) &lt;StephanR&gt;i think that is all  
(17:08) &lt;tfr&gt;Ok, then let's start with   
(17:08) &lt;tfr&gt;code sprint  
(17:11) &lt;tfr&gt;we have a new location as an option where we can meet  
(17:11) &lt;tfr&gt;https://basestack.gg/dortmund/  
(17:15) &lt;tfr&gt;They are offering also co-working workspaces and meeting rooms  
(17:15) &lt;tfr&gt;It is an interesting option and I do propose to ask for an offer  
(17:17) &lt;tfr&gt;Next step is preparing a doodle and ask for an offer for a then selected date  
(17:17) &lt;stenger&gt;+1  
(17:19) &lt;tfr&gt;I will send the link for the doodle  
(17:19) &lt;StephanR&gt;great  
(17:20) &lt;tfr&gt;Next topic  
(17:20) &lt;tfr&gt;Reference implemenation renewal   
(17:20) &lt;stenger&gt;Reference implemenation renewal: deegree webservices 3.5.6 passed all required tests. deegree OGC API is still pending (blocking issue is https://github.com/deegree/deegree-ogcapi/issues/100).  
(17:20) &lt;log-bot_&gt;deegree-ogcapi#100 Requesting features with BBOX returns features outside BBOX [bug]  
(17:20) &lt;log-bot_&gt;deegree-ogcapi#100  dstenger opened this issue on 2023-07-12 13:39 * updated 2024-03-06 16:31 * 2 comments  
(17:22) &lt;stenger&gt;30 days are left for the renewal.  
(17:25) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1672  
(17:25) &lt;log-bot_&gt;deegree3#1672 Upgrade json path library to latest version (3.5) [dependencies]  
(17:25) &lt;log-bot_&gt;deegree3#1672  copierrj wants to merge 2 commits (2 files) from deegree:upgrade_json_path_3_5  
(17:25) &lt;log-bot_&gt;deegree3#1672  build success at 2024-03-27 19:29 see https://buildserver.deegree.org/job/pull-request/job/PR-1672/1/display/redirect  
(17:25) &lt;tfr&gt;next topic  
(17:26) &lt;tfr&gt;security pull requests  
(17:26) &lt;copierrj&gt;json:  
(17:26) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1670  
(17:26) &lt;log-bot_&gt;deegree3#1670 Upgrade json path library to latest version [dependencies]  
(17:26) &lt;log-bot_&gt;deegree3#1670  copierrj wants to merge 2 commits (2 files) from deegree:upgrade_json_path  
(17:26) &lt;log-bot_&gt;deegree3#1670  build success at 2024-03-27 17:41 see https://buildserver.deegree.org/job/pull-request/job/PR-1670/1/display/redirect  
(17:26) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1672  
(17:27) &lt;tfr&gt;Please vote for both PR now #1670 and #1672:  
(17:27) &lt;tfr&gt;+1  
(17:27) &lt;stenger&gt;+1  
(17:27) &lt;StephanR&gt;+1  
(17:27) &lt;copierrj&gt;+1  
(17:28) &lt;StephanR&gt;merged both  
(17:29) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1641  
(17:29) &lt;log-bot_&gt;deegree3#1641 Bump org.springframework:spring-context from 3.2.18.RELEASE to 5.2.22.RELEASE in /uncoupled/deegree-spring [invalid,dependencies]  
(17:29) &lt;log-bot_&gt;deegree3#1641  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/uncoupled/deegree-spring/org.springframework-spring-context-5.2.22.RELEASE  
(17:29) &lt;log-bot_&gt;deegree3#1641  build success at 2024-03-27 18:06 see https://buildserver.deegree.org/job/pull-request/job/PR-1641/7/display/redirect  
(17:30) &lt;StephanR&gt;Question is should we simply merge this to get rid of the waring (even it is not used actually)  
(17:30) &lt;StephanR&gt;?  
(17:30) &lt;copierrj&gt;+1  
(17:30) &lt;tfr&gt;0  
(17:30) &lt;StephanR&gt;+1  
(17:32) &lt;stenger&gt;+1  
(17:33) &lt;tfr&gt;merged  
(17:34) &lt;StephanR&gt;created an issue regarding the uncoupled https://github.com/deegree/deegree3/issues/1676  
(17:34) &lt;log-bot_&gt;deegree3#1676 Remove uncoupled modules form source tree [TMC discussion,core]  
(17:34) &lt;log-bot_&gt;deegree3#1676  stephanr opened this issue on 2024-04-10 15:33 * updated 2024-04-10 15:33 * 0 comments  
(17:34) &lt;tfr&gt;+1  
(17:34) &lt;tfr&gt;thanks  
(17:34) &lt;tfr&gt;Next PR  
(17:34) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1669  
(17:34) &lt;log-bot_&gt;deegree3#1669 NOT-MERGEABLE Upgrade dependencies of Apache commons pool, and dbcp2 to latest version [enhancement,dependencies]  
(17:34) &lt;log-bot_&gt;deegree3#1669  tfr42 wants to merge 2 commits (4 files) from lat-lon:upgradeCommonsPool-1017  
(17:34) &lt;log-bot_&gt;deegree3#1669  build success at 2024-03-27 19:29 see https://buildserver.deegree.org/job/pull-request/job/PR-1669/2/display/redirect  
(17:35) &lt;copierrj&gt;+1  
(17:35) &lt;stenger&gt;+1  
(17:36) &lt;StephanR&gt;+1  
(17:36) &lt;tfr&gt;+1  
(17:36) &lt;StephanR&gt;merged  
(17:37) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1675  
(17:37) &lt;log-bot_&gt;deegree3#1675 NOT-MERGEABLE Enhanced GmlTool to support multiple namespaces with same prefix in one application schema (3.6) [bug,tools]  
(17:37) &lt;log-bot_&gt;deegree3#1675  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/samePrefixDifferent-9655-185-main  
(17:37) &lt;log-bot_&gt;deegree3#1675  build success at 2024-04-10 15:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1675/1/display/redirect  
(17:37) &lt;tfr&gt;and for 3.5 https://github.com/deegree/deegree3/pull/1674  
(17:37) &lt;log-bot_&gt;deegree3#1674 Enhanced GmlTool to support multiple namespaces with same prefix in one application schema (3.5) [bug,tools]  
(17:37) &lt;log-bot_&gt;deegree3#1674  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/samePrefixDifferent-9655-185  
(17:37) &lt;log-bot_&gt;deegree3#1674  build success at 2024-04-10 13:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1674/1/display/redirect  
(17:41) &lt;copierrj&gt;+1  
(17:42) &lt;tfr&gt;Please vote for both PR  
(17:42) &lt;stenger&gt;+1  
(17:42) &lt;tfr&gt;+1  
(17:42) &lt;StephanR&gt;+1  
(17:44) &lt;copierrj&gt;merged  
(17:44) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1665  
(17:44) &lt;log-bot_&gt;deegree3#1665 Fix issue where CustomConverter is ignored in table-driven feature mapping mode and provide exemplary implementations [3.5] [bug,enhancement,core]  
(17:44) &lt;log-bot_&gt;deegree3#1665  stephanr wants to merge 5 commits (8 files) from gritGmbH:enhancement/lob-converter  
(17:44) &lt;log-bot_&gt;deegree3#1665  build success at 2024-03-27 17:53 see https://buildserver.deegree.org/job/pull-request/job/PR-1665/3/display/redirect  
(17:47) &lt;copierrj&gt;+1  
(17:48) &lt;StephanR&gt;the corresponding pr for 3.6 is https://github.com/deegree/deegree3/pull/1668  
(17:48) &lt;log-bot_&gt;deegree3#1668 Fix issue where CustomConverter is ignored in table-driven feature mapping mode and provide exemplary implementations [3.6] [bug,enhancement,core]  
(17:48) &lt;log-bot_&gt;deegree3#1668  stephanr wants to merge 5 commits (8 files) from gritGmbH:enhancement/lob-converter-3.6  
(17:48) &lt;log-bot_&gt;deegree3#1668  build success at 2024-03-27 17:54 see https://buildserver.deegree.org/job/pull-request/job/PR-1668/2/display/redirect  
(17:48) &lt;tfr&gt;Please vote for both PR  
(17:48) &lt;tfr&gt;+1  
(17:49) &lt;StephanR&gt;+1  
(17:49) &lt;stenger&gt;+1  
(17:49) &lt;copierrj&gt;+1  
(17:53) &lt;copierrj&gt;merged  
(17:53) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1673 for 3.6   
(17:53) &lt;log-bot_&gt;deegree3#1673 NOT-MERGEABLE Fixed evaluation of reference data (3.6)  
(17:53) &lt;log-bot_&gt;deegree3#1673  lgoltz wants to merge 1 commits (8 files) from lat-lon:fix/gmlToolReferenceDataXPath-9590-181-main  
(17:53) &lt;log-bot_&gt;deegree3#1673  build success at 2024-04-08 09:33 see https://buildserver.deegree.org/job/pull-request/job/PR-1673/1/display/redirect  
(17:53) &lt;tfr&gt;and PR https://github.com/deegree/deegree3/pull/1667 for 3.5  
(17:53) &lt;log-bot_&gt;deegree3#1667 NOT-MERGEABLE Fixed evaluation of reference data (3.5) [bug,tools]  
(17:53) &lt;log-bot_&gt;deegree3#1667  lgoltz wants to merge 2 commits (8 files) from lat-lon:fix/gmlToolReferenceDataXPath-9590-181  
(17:53) &lt;log-bot_&gt;deegree3#1667  build success at 2024-04-08 09:33 see https://buildserver.deegree.org/job/pull-request/job/PR-1667/2/display/redirect  
(17:53) &lt;tfr&gt;Please vote for both PR  
(17:55) &lt;copierrj&gt;0  
(17:56) &lt;stenger&gt;+1  
(17:56) &lt;tfr&gt;+1  
(17:57) &lt;StephanR&gt;+1  
(17:57) &lt;copierrj&gt;merged  
(17:57) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1644  
(17:57) &lt;log-bot_&gt;deegree3#1644 Added schema to table name to create the index  [enhancement,tools]  
(17:57) &lt;log-bot_&gt;deegree3#1644  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/tableNameWithSchemaInIndex  
(17:57) &lt;log-bot_&gt;deegree3#1644  build success at 2024-03-27 18:06 see https://buildserver.deegree.org/job/pull-request/job/PR-1644/6/display/redirect  
(17:58) &lt;copierrj&gt;+1  
(17:58) &lt;StephanR&gt;+1  
(17:59) &lt;stenger&gt;+1  
(17:59) &lt;tfr&gt;+1  
(17:59) &lt;copierrj&gt;merged  
(18:00) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1629  
(18:00) &lt;log-bot_&gt;deegree3#1629 Add support of srsName in StoredQueries [enhancement,WFS]  
(18:00) &lt;log-bot_&gt;deegree3#1629  lgoltz wants to merge 3 commits (2 files) from lat-lon:feature/srsNameStoredQuery-X-2307  
(18:00) &lt;log-bot_&gt;deegree3#1629  build success at 2024-03-27 18:18 see https://buildserver.deegree.org/job/pull-request/job/PR-1629/9/display/redirect  
(18:00) &lt;tfr&gt;+1  
(18:01) &lt;copierrj&gt;+1  
(18:01) &lt;stenger&gt;+1  
(18:01) &lt;StephanR&gt;+1  
(18:01) &lt;copierrj&gt;merged  
(18:03) &lt;tfr&gt;Final topic  
(18:03) &lt;stenger&gt;https://github.com/deegree/deegree-workspaces/pull/15  
(18:03) &lt;log-bot_&gt;deegree-workspaces#15 Set dbcp2 in ogcapi-workspace  
(18:03) &lt;log-bot_&gt;deegree-workspaces#15  dstenger wants to merge 1 commits (1 files) from deegree:dstenger-patch-1  
(18:04) &lt;stenger&gt;+1  
(18:04) &lt;copierrj&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) &lt;tfr&gt;+1  
(18:05) &lt;copierrj&gt;merged  
(18:05) &lt;stenger&gt;https://github.com/deegree/deegree-workspaces/pull/16  
(18:05) &lt;log-bot_&gt;deegree-workspaces#16 Updated ogcapi-workspace: removed configVersion, updated schemaLocation  
(18:05) &lt;log-bot_&gt;deegree-workspaces#16  lgoltz wants to merge 1 commits (11 files) from lat-lon:removeConfigVersionUpdateSchemaUrls-9586  
(18:06) &lt;copierrj&gt;+1  
(18:06) &lt;StephanR&gt;+1  
(18:06) &lt;tfr&gt;+1  
(18:08) &lt;stenger&gt;+1  
(18:08) &lt;copierrj&gt;merged  
(18:09) &lt;tfr&gt;Shall we prepare a bugfix version 3.5.7?  
(18:09) &lt;copierrj&gt;+1  
(18:09) &lt;tfr&gt;+1  
(18:09) &lt;stenger&gt;+1  
(18:10) &lt;StephanR&gt;+1  
(18:12) &lt;tfr&gt;I will prepare the release  
(18:12) &lt;tfr&gt;Next meeting?  
(18:12) &lt;copierrj&gt;24th  
(18:12) &lt;tfr&gt;+1  
(18:12) &lt;copierrj&gt;of April  
(18:12) &lt;stenger&gt;+1  
(18:12) &lt;copierrj&gt;17:00h:18:00h CET  
(18:12) &lt;copierrj&gt;+1  
(18:12) &lt;StephanR&gt;+1  
(18:13) &lt;tfr&gt;Thank you, talk to you soon  
(18:13) &lt;copierrj&gt;bye  
(18:13) - copierrj quit (Quit: Client closed)  
(18:13) &lt;StephanR&gt;Thank you  
(18:13) &lt;stenger&gt;Bye  
