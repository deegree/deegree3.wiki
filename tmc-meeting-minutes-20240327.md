# Meeting Minutes 2024-03-27

(16:59) - https://www.deegree.org (#deegree)  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;tfr42&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/out-kouo-deq  
(17:02) - tfr joined  
(17:07) - copierrj joined  
(17:07) &lt;copierrj&gt;hi  
(17:07) &lt;StephanR&gt;Hi  
(17:07) &lt;StephanR&gt;https://meet.google.com/out-kouo-deq  
(17:10) &lt;copierrj&gt;Agenda:  
(17:10) &lt;tfr&gt;What is on our agenda for today?  
(17:11) &lt;tfr&gt;Chat log from last meeting  
(17:11) &lt;tfr&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240306  
(17:11) &lt;copierrj&gt;security issues  
(17:11) &lt;copierrj&gt;pull requests  
(17:15) &lt;tfr&gt;Next date for community code sprint  
(17:18) &lt;tfr&gt;Proposed months to meet are May and June  
(17:18) &lt;tfr&gt;I will setup a doodle to ask for dates.  
(17:19) &lt;tfr&gt;Shall we meet for 2 or 3 days?  
(17:20) &lt;tfr&gt;I am up to both, prefered Wed-Fri  
(17:21) &lt;copierrj&gt;let's setup a doodle for 3 days  
(17:21) &lt;StephanR&gt;+1  
(17:22) &lt;tfr&gt;Status of releases 3.4, 3.5 and 3.6  
(17:24) &lt;tfr&gt;The versions 3.4.35, 3.5.6 and 3.6.0-pre1 have been prepared and published to nexus and docker hub  
(17:25) &lt;tfr&gt;Tests of all thre versions are not performed yet  
(17:25) &lt;tfr&gt;As soon as tests are completed the website will be updated  
(17:25) &lt;tfr&gt;following the checklist in https://github.com/deegree/deegree3/wiki/Releasing-deegree  
(17:27) &lt;tfr&gt;All releases are listed here https://github.com/deegree/deegree3/releases  
(17:34) &lt;tfr&gt;For version 3.6. we still have a blocking issue related to the admin console https://github.com/deegree/deegree3/issues/1654  
(17:34) &lt;log-bot_&gt;deegree3#1654 deegree admin console not fully functional after migration to Faces 4.0 [bug,contributions welcome,blocks release,console]  
(17:34) &lt;log-bot_&gt;deegree3#1654  tfr42 opened this issue on 2024-02-25 09:54 * updated 2024-03-15 10:25 * 0 comments  
(17:35) &lt;tfr&gt;We got contacted by an volunteer to help on preparing the final release version 3.6. May be he can help on this issue. I will ask.  
(17:37) &lt;tfr&gt;The issue releated the console which shall be fixed is documented here https://github.com/deegree/deegree3/issues/1662  
(17:37) &lt;log-bot_&gt;deegree3#1662 Button 'Setup tables' causes HTTP Status 500 – Internal Server Error [bug,console]  
(17:37) &lt;log-bot_&gt;deegree3#1662  julianzz98 opened this issue on 2024-03-08 13:31 * updated 2024-03-18 11:45 * 1 comments  
(17:39) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1660  
(17:39) &lt;log-bot_&gt;deegree3#1660 Incorrect HTTP status code returned for spatial join request for WFS [WFS]  
(17:39) &lt;log-bot_&gt;deegree3#1660  Kate-Lyndegaard opened this issue on 2024-03-04 08:01 * updated 2024-03-13 19:34 * 0 comments  
(17:42) &lt;tfr&gt;Securit issues  
(17:43) &lt;tfr&gt;https://github.com/deegree/deegree3/security/dependabot  
(17:44) &lt;tfr&gt;Regarding the https://github.com/deegree/deegree3/security/dependabot/51   
(17:44) &lt;tfr&gt;The PR may be related https://github.com/deegree/deegree3/pull/1663  
(17:44) &lt;log-bot_&gt;deegree3#1663 Upgrade dependencies and maven plugins (3.5) [dependencies]  
(17:44) &lt;log-bot_&gt;deegree3#1663  tfr42 wants to merge 1 commits (1 files) from lat-lon:feature/upgradeDependenciesOgcApi-9567  
(17:44) &lt;log-bot_&gt;deegree3#1663  build success at 2024-03-11 21:00 see https://buildserver.deegree.org/job/pull-request/job/PR-1663/1/display/redirect  
(17:46) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1670  
(17:46) &lt;log-bot_&gt;deegree3#1670 Upgrade json path  
(17:46) &lt;log-bot_&gt;deegree3#1670  copierrj wants to merge 2 commits (2 files) from deegree:upgrade_json_path  
(17:55) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1651 for 3.5  
(17:55) &lt;log-bot_&gt;deegree3#1651 Ensure mapping for inline features (deegree 3.5) [bug]  
(17:55) &lt;log-bot_&gt;deegree3#1651  lgoltz wants to merge 1 commits (3 files) from lat-lon:considerInlineFeatures-9552-181  
(17:55) &lt;log-bot_&gt;deegree3#1651  build success at 2024-03-07 23:13 see https://buildserver.deegree.org/job/pull-request/job/PR-1650/3/display/redirect  
(17:57) &lt;tfr&gt;+1  
(17:57) &lt;StephanR&gt;+1  
(17:58) &lt;copierrj&gt;+1  
(17:58) &lt;StephanR&gt;merged  
(17:58) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1650  
(17:59) &lt;log-bot_&gt;deegree3#1650 Ensure mapping for inline features (deegree 3.6) [bug]  
(17:59) &lt;log-bot_&gt;deegree3#1650  lgoltz wants to merge 1 commits (3 files) from lat-lon:considerInlineFeatures-9552-181  
(17:59) &lt;log-bot_&gt;deegree3#1650  build success at 2024-03-07 23:13 see https://buildserver.deegree.org/job/pull-request/job/PR-1650/3/display/redirect  
(17:59) &lt;tfr&gt;for 3.6  
(17:59) &lt;StephanR&gt;+1  
(17:59) &lt;tfr&gt;+1  
(17:59) &lt;copierrj&gt;+1  
(17:59) &lt;StephanR&gt;merged  
(18:00) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1667 for 3.5  
(18:00) &lt;log-bot_&gt;deegree3#1667 NOT-MERGEABLE Fixed evaluation of reference data (3.5) [bug,tools]  
(18:00) &lt;log-bot_&gt;deegree3#1667  lgoltz wants to merge 1 commits (8 files) from lat-lon:fix/gmlToolReferenceDataXPath-9590-181  
(18:00) &lt;log-bot_&gt;deegree3#1667  build success at 2024-03-14 07:00 see https://buildserver.deegree.org/job/pull-request/job/PR-1666/1/display/redirect  
(18:01) &lt;copierrj&gt;needs rebase  
(18:01) &lt;tfr&gt;skipped for now  
(18:01) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1663 for 3.5  
(18:03) &lt;copierrj&gt;+1  
(18:03) &lt;tfr&gt;+1  
(18:03) &lt;StephanR&gt;+1  
(18:03) &lt;StephanR&gt;merged  
(18:03) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1671  
(18:03) &lt;log-bot_&gt;deegree3#1671 Upgrade dependencies gson, commons-collections4 and maven plugins (3.6) [dependencies]  
(18:03) &lt;log-bot_&gt;deegree3#1671  tfr42 wants to merge 1 commits (1 files) from lat-lon:feature/upgradeDependenciesOgcApi-9567  
(18:03) &lt;log-bot_&gt;deegree3#1671  build success at 2024-03-11 21:00 see https://buildserver.deegree.org/job/pull-request/job/PR-1663/1/display/redirect  
(18:03) &lt;tfr&gt;for 3.6  
(18:04) &lt;copierrj&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) &lt;tfr&gt;+1  
(18:04) &lt;StephanR&gt;merged  
(18:07) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1664  
(18:07) &lt;log-bot_&gt;deegree3#1664 Return false is geometry property does not exists (3.6) [WFS]  
(18:07) &lt;log-bot_&gt;deegree3#1664  lgoltz wants to merge 2 commits (3 files) from lat-lon:fix/isGeomTypeOptionalGeometries-XPLANBOX-2615  
(18:07) &lt;log-bot_&gt;deegree3#1664  build success at 2024-03-19 17:01 see https://buildserver.deegree.org/job/pull-request/job/PR-1664/2/display/redirect  
(18:13) &lt;copierrj&gt;+1  
(18:13) &lt;StephanR&gt;+1  
(18:13) &lt;tfr&gt;+1  
(18:13) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1670  
(18:13) &lt;log-bot_&gt;deegree3#1670 NOT-MERGEABLE Upgrade json path library to latest version [dependencies]  
(18:13) &lt;log-bot_&gt;deegree3#1670  copierrj wants to merge 2 commits (2 files) from deegree:upgrade_json_path  
(18:13) &lt;StephanR&gt;#1664 -&gt; merged  
(18:19) &lt;tfr&gt;let  
(18:20) &lt;tfr&gt;let's skip PR #1670 for today and merge it together with the PR for 3.5 line  
(18:20) &lt;tfr&gt;That's it for today.   
(18:20) &lt;tfr&gt;Next meeting?  
(18:20) &lt;tfr&gt;in 2 weeks   
(18:21) &lt;copierrj&gt;10th of April 2024  
(18:21) &lt;tfr&gt;+1  
(18:21) &lt;copierrj&gt;17:00-18:00 CET  
(18:21) &lt;copierrj&gt;+1  
(18:21) &lt;tfr&gt;+1  
(18:21) &lt;StephanR&gt;+1  
(18:22) &lt;tfr&gt;Thank you. Talk to you in 2 weeks  
