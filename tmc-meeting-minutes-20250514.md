# Meeting Minutes 2025-05-14

(17:02) &lt;dstenger&gt;Hi  
(17:02) &lt;StephanR&gt;Hi  
(17:03) &lt;StephanR&gt;https://meet.google.com/drr-qnsn-uio  
(17:07) - copierrj joined  
(17:07) &lt;copierrj&gt;hi  
(17:07) &lt;StephanR&gt;Hi  
(17:07) &lt;StephanR&gt;https://meet.google.com/drr-qnsn-uio  
(17:10) &lt;copierrj&gt;agenda:  
(17:11) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1757  
(17:11) &lt;log-bot&gt;deegree3#1757 Fix recognization of deprecated FeatureCollections in deegree (3.5) [tools,core]  
(17:11) &lt;log-bot&gt;deegree3#1757  lgoltz wants to merge 3 commits (17 files) from lat-lon:feature/recognitionDeprecatedTypes-3.5-10004-1752  
(17:11) &lt;log-bot&gt;deegree3#1757  build success at 2025-04-16 21:08 see https://buildserver.deegree.org/job/pull-request/job/PR-1757/13/display/redirect  
(17:11) &lt;copierrj&gt;this PR we decided to postpone  
(17:11) &lt;StephanR&gt;Meeting minutes from last meeting: https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250430  
(17:11) - tfr42 quit (Remote host closed the connection)  
(17:11) - tfr42 joined  
(17:11) &lt;tfr42&gt;Hi   
(17:11) &lt;StephanR&gt;Hi  
(17:11) &lt;StephanR&gt;https://meet.google.com/drr-qnsn-uio  
(17:12) &lt;tfr42&gt;Please start I will join later  
(17:13) &lt;dstenger&gt;PRs for 3.6  
(17:14) &lt;copierrj&gt;(added a comment: https://github.com/deegree/deegree3/pull/1757#issuecomment-2880623251)  
(17:19) &lt;dstenger&gt;I propose to add the https://github.com/deegree/deegree3/pull/1730 and https://github.com/deegree/deegree3/pull/1729  
(17:19) &lt;log-bot&gt;deegree3#1730 Enhance bbox requests without geometry property to consider all geometry properties (3.5) [enhancement]  
(17:19) &lt;log-bot&gt;deegree3#1730  lgoltz wants to merge 1 commits (13 files) from lat-lon:feature/multipleGeomProperties-9885-32  
(17:19) &lt;log-bot&gt;deegree3#1730  build success at 2025-04-16 21:18 see https://buildserver.deegree.org/job/pull-request/job/PR-1730/15/display/redirect  
(17:19) &lt;log-bot&gt;deegree3#1729 Added calculation of the bounding box across multiple geometry columns for PostgreSQL (3.5) [enhancement,needs discussion,breaking]  
(17:19) &lt;log-bot&gt;deegree3#1729  julianzz98 wants to merge 2 commits (6 files) from lat-lon:feature/calvEnvelopeMultipleBbox-9727-30  
(17:19) &lt;log-bot&gt;deegree3#1729  build success at 2025-04-16 21:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1729/17/display/redirect  
(17:21) &lt;StephanR&gt;Question: Are we ready to start the release process for 3.6 ? (prepare a pre-release)  
(17:22) &lt;copierrj&gt;https://github.com/deegree/deegree3/issues/1464  
(17:22) &lt;log-bot&gt;deegree3#1464 Preparing next release version (deegree web services 3.6) [needs discussion,TMC discussion]  
(17:22) &lt;log-bot&gt;deegree3#1464  tfr42 opened this issue on 2023-02-01 17:35 * updated 2025-04-10 18:09 * 13 comments  
(17:24) &lt;dstenger&gt;Let's discuss issues/PRs of https://github.com/deegree/deegree3/milestone/68  
(17:25) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1809  
(17:25) &lt;log-bot&gt;deegree3#1809 Upgraded dependencies to latest minor/bugfix version [dependencies]  
(17:25) &lt;log-bot&gt;deegree3#1809  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/upgradeDependencies-3.6-XPLANBOX-3570  
(17:25) &lt;log-bot&gt;deegree3#1809  build success at 2025-04-30 17:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1809/2/display/redirect  
(17:26) &lt;copierrj&gt;+1  
(17:26) &lt;dstenger&gt;+1  
(17:26) &lt;StephanR&gt;+1  
(17:26) &lt;copierrj&gt;merged  
(17:27) &lt;julianzz98&gt;+1  
(17:28) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1608  
(17:28) &lt;log-bot&gt;deegree3#1608 DRAFT Reenable disabled unit test and fix bugs [tests]  
(17:28) &lt;log-bot&gt;deegree3#1608  copierrj wants to merge 4 commits (2 files) from deegree:fix_1096_2  
(17:28) &lt;log-bot&gt;deegree3#1608  build success at 2025-04-30 18:37 see https://buildserver.deegree.org/job/pull-request/job/PR-1608/49/display/redirect  
(17:30) - copierrj quit (Quit: Client closed)  
(17:31) &lt;dstenger&gt;I propose to remove this PR from 3.6 milestone as it will probably not resolved before releasing 3.6.  
(17:32) - copierrj joined  
(17:32) &lt;copierrj&gt;no clear path to fix this PR unfortunately  
(17:32) &lt;julianzz98&gt;+1  
(17:32) &lt;dstenger&gt;+1  
(17:32) &lt;StephanR&gt;+1  
(17:32) &lt;copierrj&gt;+1  
(17:33) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/1764  
(17:33) &lt;log-bot&gt;deegree3#1764 Remove deprecated and unused functionalities in deegree console [documentation,console]  
(17:33) &lt;log-bot&gt;deegree3#1764  julianzz98 opened this issue on 2024-11-18 20:17 * updated 2025-02-20 01:22 * 3 comments  
(17:33) &lt;julianzz98&gt;I propose to remove this PR from 3.6 milestone as it is not needed for releasing 3.6.  
(17:34) &lt;copierrj&gt;+1  
(17:36) - dstenger quit (Quit: Client closed)  
(17:38) - dstenger joined  
(17:44) &lt;julianzz98&gt;Okay after discussion, I propose that we keep the issue in milestone 3.6 and remove the functionalities only on the "outside" (e.g buttons) but keep the code.  
(17:44) &lt;copierrj&gt;+1  
(17:44) &lt;StephanR&gt;+1  
(17:44) &lt;dstenger&gt;+1  
(17:44) &lt;julianzz98&gt;+1  
(17:47) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/471  
(17:47) &lt;log-bot&gt;deegree3#471 FeatureStore GML application schema wizard is missing in 3.4 [bug,contributions welcome,documentation,console]  
(17:47) &lt;log-bot&gt;deegree3#471  dstenger opened this issue on 2015-01-10 14:51 * updated 2025-04-16 16:28 * 9 comments  
(17:50) &lt;StephanR&gt;I would propose to mark this issue as an duplicate off #1764 and close it as we are planing to remove these buttons for the wizzard.  
(17:51) &lt;julianzz98&gt;+1  
(17:51) &lt;copierrj&gt;+1  
(17:51) &lt;tfr42&gt;+1  
(17:51) &lt;StephanR&gt;+1  
(17:52) &lt;dstenger&gt;I propose to close this+1 issue as it is covered by https://github.com/deegree/deegree3/issues/1764.  
(17:52) &lt;dstenger&gt;+1  
(17:56) &lt;StephanR&gt;Added an closing comment on https://github.com/deegree/deegree3/issues/471  
(17:59) - julianzz98 quit (Quit: Client closed)  
(17:59) - dstenger quit (Quit: Client closed)  
(18:03) - dstenger joined  
(18:16) &lt;StephanR&gt;So regarding the question to when start the release cycle, we concluded to decide in next meeting if we want to incude the PR #1729,1730,1731,1732 and also when to create an release candidate.  
(18:16) &lt;dstenger&gt;+1  
(18:16) &lt;StephanR&gt;+1  
(18:16) &lt;copierrj&gt;+1  
(18:18) &lt;dstenger&gt;Next meeting 28th of May at 17:00?  
(18:18) &lt;StephanR&gt;+1  
(18:18) &lt;dstenger&gt;+1  
(18:18) &lt;copierrj&gt;+1  
(18:19) &lt;tfr42&gt;+1  
(18:24) &lt;copierrj&gt;bye  
