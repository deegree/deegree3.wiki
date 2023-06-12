# Meeting Minutes 2023-06-07

(17:00) &lt;StephanR&gt;Hi  
(17:00) &lt;dstenger[m]&gt;Hi  
(17:00) &lt;julianzz[m]&gt;Hello!  
(17:01) - tfr joined  
(17:01) &lt;tfr&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/hoj-amwn-hzq  
(17:04) &lt;StephanR&gt;https://meet.google.com/hoj-amwn-hzq  
(17:04) &lt;dstenger[m]&gt;Is there already a voice channel?  
(17:07) - stenger joined  
(17:09) &lt;tfr&gt;What is on our agenda for today?  
(17:09) &lt;tfr&gt;1) status of 3.5-RC1  
(17:10) &lt;StephanR&gt;2) Pull-Requests for deegree3  
(17:10) &lt;tfr&gt;2) branch protection rules currently applied to main branch  
(17:10) &lt;tfr&gt;3) branch protection rules currently applied to main branch  
(17:11) &lt;tfr&gt;4) pull request for main-3.4  
(17:12) &lt;tfr&gt;5) FOSS4G  
(17:12) &lt;tfr&gt;6) OGC compliance badge status  
(17:13) &lt;tfr&gt;Anything else?  
(17:13) &lt;tfr&gt;Let's start with   
(17:13) &lt;tfr&gt;5) FOSS4G   
(17:14) &lt;tfr&gt;Slides for AGM are ready - https://docs.google.com/presentation/d/1Ev7RrX_L4fmsRPcu36Z1aMgvoRyLdOpY8dH6Pf4FTxE/edit#slide=id.g3fdcab0c8e_168_0  
(17:15) &lt;tfr&gt;slides for presentation are still work in progress  
(17:16) &lt;stenger&gt;deegree presentation will be on 2023-06-30, 14:00–14:30 (Europe/Tirane)  
(17:17) &lt;stenger&gt;https://talks.osgeo.org/foss4g-2023/talk/QDS7YC/  
(17:18) &lt;stenger&gt;Idea: Slide about GMLLoader and recent updates  
(17:20) &lt;tfr&gt;next topic - 6) OGC compliance badge status  
(17:24) &lt;stenger&gt;Badges still not available, but OGC Registry already lists deegree as reference implementations  
(17:26) &lt;tfr&gt;next topic - 1) status of 3.5-RC1   
(17:26) &lt;tfr&gt;so far no feedback from users  
(17:27) &lt;tfr&gt;docker image with v3.5-RC1 is available on docker hub  
(17:27) &lt;julianzz[m]&gt;docker image for 3.5-RC1 still needs a deeper test, but so far its running  
(17:29) &lt;tfr&gt;ok, thanks   
(17:29) &lt;tfr&gt;next topic - 3) branch protection rules currently applied to main branch  
(17:30) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1530  
(17:30) &lt;log-bot&gt;deegree3#1530 GmlLoader: Added log statement [tools]  
(17:30) &lt;log-bot&gt;deegree3#1530  lgoltz wants to merge 2 commits (1 files) from lat-lon:logStatementNoOfFeaturesProcessed  
(17:30) &lt;log-bot&gt;deegree3#1530  build success at 2023-06-07 12:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1530/2/display/redirect  
(17:30) &lt;StephanR&gt;this one shows that a review is required  
(17:31) &lt;StephanR&gt;for example another pr like #1532 does not require a review  
(17:31) &lt;tfr&gt;The current status is documented in issue https://github.com/deegree/infrastructure/issues/76 (private repository)  
(17:54) &lt;StephanR&gt;deegree-ci is also configured in the organization at https://github.com/orgs/deegree/people?query=deegree  
(17:56) &lt;tfr&gt;issue #76 updated with next steps  
(17:57) &lt;tfr&gt;Ok, still time for some PR?  
(17:57) &lt;StephanR&gt;sure  
(17:59) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1532 for deegree main-3.4 branch!  
(17:59) &lt;log-bot&gt;deegree3#1532 Upgrading maven site plugins  [enhancement,documentation,dependencies]  
(17:59) &lt;log-bot&gt;deegree3#1532  tfr42 wants to merge 2 commits (3 files) from lat-lon:upgradeMvnSitePlugins-3.4  
(18:00) &lt;julianzz[m]&gt;+1  
(18:00) &lt;stenger&gt;+1  
(18:01) &lt;StephanR&gt;+1  
(18:03) &lt;tfr&gt;+1  
(18:03) &lt;StephanR&gt;merged  
(18:03) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1531  
(18:03) &lt;log-bot&gt;deegree3#1531 Upgrading Spring Core to 5.3.27, Spring Boot to 2.5.15 and Spring Batch to 4.3.8 [enhancement,CVE,dependencies]  
(18:03) &lt;log-bot&gt;deegree3#1531  tfr42 wants to merge 1 commits (1 files) from lat-lon:upgradeSpringDepsFor3.4  
(18:03) &lt;log-bot&gt;deegree3#1531  build success at 2023-06-07 15:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1531/1/display/redirect  
(18:03) &lt;julianzz[m]&gt;+1  
(18:04) &lt;stenger&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:05) &lt;tfr&gt;+1  
(18:05) &lt;StephanR&gt;merged  
(18:05) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1528  
(18:05) &lt;log-bot&gt;deegree3#1528 Enhanced pipeline to publish artifacts on jenkins [enhancement,CI and build]  
(18:05) &lt;log-bot&gt;deegree3#1528  tfr42 wants to merge 1 commits (1 files) from deegree:fix/revertPathArchiveArtifacts  
(18:05) &lt;log-bot&gt;deegree3#1528  build success at 2023-06-05 14:29 see https://buildserver.deegree.org/job/pull-request/job/fix%252FrevertPathArchiveArtifacts/1/display/redirect  
(18:05) &lt;log-bot&gt;deegree3#1528  build success at 2023-06-05 16:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1528/1/display/redirect  
(18:12) &lt;StephanR&gt;I think the changes will only currently only apply to release builds, is that intended ?  
(18:13) &lt;tfr&gt;I will enhance the PR to archive the artifacts created from PR builds  
(18:14) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1529  
(18:14) &lt;log-bot&gt;deegree3#1529 Improved documentation for setting deegree workspace root [enhancement,documentation]  
(18:14) &lt;log-bot&gt;deegree3#1529  tfr42 wants to merge 1 commits (4 files) from lat-lon:enhanceDocumentationWorkspaceLoc  
(18:14) &lt;log-bot&gt;deegree3#1529  build success at 2023-06-05 18:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1529/1/display/redirect  
(18:15) &lt;julianzz[m]&gt;+1  
(18:15) &lt;stenger&gt;+1  
(18:15) &lt;tfr&gt;+1  
(18:16) &lt;StephanR&gt;+1  
(18:17) &lt;StephanR&gt;merged  
(18:20) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1530  
(18:20) &lt;log-bot&gt;deegree3#1530 GmlLoader: Added log statement [tools]  
(18:20) &lt;log-bot&gt;deegree3#1530  lgoltz wants to merge 2 commits (1 files) from lat-lon:logStatementNoOfFeaturesProcessed  
(18:20) &lt;log-bot&gt;deegree3#1530  build success at 2023-06-07 12:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1530/2/display/redirect  
(18:20) &lt;StephanR&gt;+1  
(18:20) &lt;tfr&gt;+1  
(18:21) &lt;julianzz[m]&gt;+1  
(18:21) &lt;stenger&gt;+1  
(18:21) &lt;StephanR&gt;merged  
(18:22) &lt;tfr&gt;Next TMC meeting 21st June 2023, 1700 CEST  
(18:22) &lt;stenger&gt;+1  
(18:23) &lt;julianzz[m]&gt;https://github.com/deegree/deegree3/pull/1489  
(18:23) &lt;log-bot&gt;deegree3#1489 Improved tests for GMLGeometryValidator handling left- and right-handed CRS [enhancement,CI and build]  
(18:23) &lt;log-bot&gt;deegree3#1489  manuelaromero-guadaltel wants to merge 1 commits (9 files) from guadaltel:issue-1480  
(18:23) &lt;log-bot&gt;deegree3#1489  build success at 2023-05-15 16:13 see https://buildserver.deegree.org/job/pull-request/job/PR-1489/7/display/redirect  
(18:25) &lt;StephanR&gt;June 21st works for me  
(18:25) &lt;julianzz[m]&gt;same  
(18:26) &lt;tfr&gt;+1  
(18:34) &lt;stenger&gt;Bye  
(18:34) - stenger quit (Quit: Client closed)  
(18:34) &lt;julianzz[m]&gt;bye  
