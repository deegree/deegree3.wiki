# Meeting Minutes 2024-03-06

(17:00) &lt;StephanR&gt;Hi  
(17:01) - julianzz98 joined  
(17:01) &lt;julianzz98&gt;Hi  
(17:01) &lt;stenger&gt;Hi  
(17:01) &lt;tfr42&gt;Hi  
(17:02) &lt;julianzz98&gt;do we have a meeting link already?  
(17:03) &lt;StephanR&gt;https://meet.google.com/gak-gbod-nue  
(17:06) &lt;tfr42&gt;What is on our agenda for today?  
(17:07) &lt;tfr42&gt;Chat log from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240221  
(17:08) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1630  
(17:08) &lt;log-bot_&gt;deegree3#1630 Enhance configurability of WFS output format for defaults and CSV [enhancement,ready,WFS,schema change]  
(17:08) &lt;log-bot_&gt;deegree3#1630  stephanr wants to merge 7 commits (8 files) from gritGmbH:enhancement/better-csv-encoding  
(17:08) &lt;log-bot_&gt;deegree3#1630  build success at 2024-03-06 14:43 see https://buildserver.deegree.org/job/pull-request/job/PR-1630/3/display/redirect  
(17:09) &lt;stenger&gt;Compliance renewal of reference implementations  
(17:09) &lt;tfr42&gt;Status of Server and Jenkins  - https://github.com/deegree/infrastructure/issues/89  
(17:09) &lt;tfr42&gt;User meeting at FOSSGIS conference in Hamburg  
(17:10) &lt;tfr42&gt;https://pretalx.com/fossgis2024/talk/7RSLDS/  
(17:10) &lt;stenger&gt;Status of release of deegree OGC API  
(17:10) &lt;stenger&gt;Pull request of deegree3  
(17:11) &lt;tfr42&gt;Preparing releases for 3.5 and 3.6  
(17:11) &lt;tfr42&gt;deegree account on mastodon  
(17:11) - copierrj joined  
(17:11) &lt;copierrj&gt;hi  
(17:11) &lt;StephanR&gt;Hi  
(17:11) &lt;StephanR&gt;https://meet.google.com/gak-gbod-nue  
(17:15) &lt;tfr42&gt;Ok, let's start with the general topics  
(17:16) &lt;tfr42&gt;1. User meeting at FOSSGIS conference in Hamburg  
(17:16) &lt;tfr42&gt;Thursday 21st of March in Hamburg. Everyone is welcome  
(17:16) &lt;tfr42&gt;https://pretalx.com/fossgis2024/talk/7RSLDS/  
(17:18) &lt;tfr42&gt;Please bring your deegree T-Shirt!  
(17:18) &lt;tfr42&gt;Very important  
(17:18) &lt;stenger&gt;Next topic, compliance renewal of reference implementations  
(17:19) &lt;tfr42&gt;The process has to be done by mid of May  
(17:19) &lt;tfr42&gt;There is a open issue to be resolved before https://github.com/deegree/deegree-ogcapi/issues/100  
(17:19) &lt;log-bot_&gt;deegree-ogcapi#100 Requesting features with BBOX returns features outside BBOX [bug]  
(17:19) &lt;log-bot_&gt;deegree-ogcapi#100  dstenger opened this issue on 2023-07-12 13:39 * updated 2024-01-08 11:40 * 1 comments  
(17:21) - copierrj quit (Quit: Client closed)  
(17:23) - copierrj joined  
(17:33) &lt;stenger&gt;I will check if this issue can also be reproduced with deegree-webservices (WFS) and create corresponding issues in deegree3 and ETS issue trackers.  
(17:34) &lt;stenger&gt;Stephan and I will meet to install a current release of deegree-webservices on cite.deegree.org Server.  
(17:34) &lt;tfr42&gt;very good  
(17:34) &lt;copierrj&gt;great!  
(17:34) &lt;tfr42&gt;short update on Status of Server and Jenkins  - https://github.com/deegree/infrastructure/issues/89  
(17:41) - copierrj quit (Quit: Client closed)  
(17:42) &lt;tfr42&gt;No further action is required. We will keep an eye on the server is there is any sign that it has been compromised.  
(17:42) &lt;StephanR&gt;thanks for that!  
(17:42) &lt;tfr42&gt;Next topic  
(17:42) &lt;tfr42&gt;deegree account on mastodon  
(17:43) - copierrj joined  
(17:43) &lt;StephanR&gt;great!  
(17:43) &lt;tfr42&gt;deegree is on https://fosstodon.org/@deegree  
(17:45) &lt;tfr42&gt;No integration is done on our website deegree.org to show postings  
(17:46) &lt;tfr42&gt;And no posts have been published on mastodon so far  
(17:46) &lt;StephanR&gt;I think it is a good idea to at least cross post there as well  
(17:47) &lt;stenger&gt;I agree  
(17:47) &lt;tfr42&gt;Yes, we should do so.   
(17:49) &lt;tfr42&gt;Next topic PR  
(17:49) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1630  
(17:49) &lt;log-bot_&gt;deegree3#1630 Enhance configurability of WFS output format for defaults and CSV [enhancement,ready,WFS,schema change]  
(17:49) &lt;log-bot_&gt;deegree3#1630  stephanr wants to merge 7 commits (8 files) from gritGmbH:enhancement/better-csv-encoding  
(17:49) &lt;log-bot_&gt;deegree3#1630  build success at 2024-03-06 14:43 see https://buildserver.deegree.org/job/pull-request/job/PR-1630/3/display/redirect  
(17:59) &lt;copierrj&gt;+1  
(17:59) &lt;StephanR&gt;+1  
(17:59) &lt;julianzz98&gt;+1  
(17:59) &lt;stenger&gt;+1  
(17:59) &lt;tfr42&gt;+1  
(18:00) &lt;tfr42&gt;PR merged  
(18:00) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1656  
(18:00) &lt;log-bot_&gt;deegree3#1656 Upgraded dependencies to latest bugfix versions (3.6) [dependencies]  
(18:00) &lt;log-bot_&gt;deegree3#1656  tfr42 wants to merge 2 commits (2 files) from lat-lon:fix/upgradeDependencies-3.6  
(18:00) &lt;log-bot_&gt;deegree3#1656  build success at 2024-03-06 11:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1656/3/display/redirect  
(18:01) &lt;stenger&gt;+1  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;tfr42&gt;+1  
(18:03) &lt;StephanR&gt;merged  
(18:03) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1655  
(18:03) &lt;log-bot_&gt;deegree3#1655 Upgraded dependencies to latest bugfix versions (3.5) [dependencies]  
(18:03) &lt;log-bot_&gt;deegree3#1655  tfr42 wants to merge 2 commits (2 files) from lat-lon:fix/upgradeDependencies-3.5  
(18:03) &lt;log-bot_&gt;deegree3#1655  build success at 2024-03-05 16:33 see https://buildserver.deegree.org/job/pull-request/job/PR-1655/2/display/redirect  
(18:04) &lt;stenger&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) &lt;tfr42&gt;+1  
(18:04) &lt;copierrj&gt;+1  
(18:04) &lt;StephanR&gt;merged  
(18:04) &lt;julianzz98&gt;+1  
(18:04) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1657  
(18:04) &lt;log-bot_&gt;deegree3#1657 Upgraded dependencies to latest bugfix versions (3.4) [dependencies]  
(18:04) &lt;log-bot_&gt;deegree3#1657  tfr42 wants to merge 2 commits (3 files) from lat-lon:fix/upgradeDependencies-3.4  
(18:04) &lt;log-bot_&gt;deegree3#1657  build success at 2024-02-26 20:31 see https://buildserver.deegree.org/job/pull-request/job/PR-1657/2/display/redirect  
(18:04) &lt;tfr42&gt;This is a PR for main-3.4   
(18:04) &lt;tfr42&gt;it is not intended to publish it on the website   
(18:04) &lt;copierrj&gt;+1  
(18:05) &lt;julianzz98&gt;+1  
(18:05) &lt;tfr42&gt;+1  
(18:05) &lt;StephanR&gt;+1  
(18:05) &lt;stenger&gt;+1  
(18:05) &lt;StephanR&gt;merged  
(18:05) &lt;julianzz98&gt;have to leave, bye and have a good day!  
(18:06) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1659  
(18:06) &lt;log-bot_&gt;deegree3#1659 Improves resource handling and added possibility to close streams in pools [enhancement,WMS,core]  
(18:06) &lt;log-bot_&gt;deegree3#1659  lgoltz wants to merge 3 commits (7 files) from lat-lon:closeGeoTiffStreamsAddedClearPool-XPLANBOX-2608  
(18:06) &lt;log-bot_&gt;deegree3#1659  build success at 2024-02-29 16:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1659/1/display/redirect  
(18:09) &lt;copierrj&gt;+1  
(18:09) &lt;tfr42&gt;+1  
(18:09) &lt;stenger&gt;+1  
(18:10) &lt;StephanR&gt;+1  
(18:11) &lt;copierrj&gt;merged  
(18:12) &lt;StephanR&gt;Sidenode added needs_rebase to https://github.com/deegree/deegree3/pull/1596 as it has conflicts  
(18:12) &lt;log-bot_&gt;deegree3#1596 NOT-MERGEABLE Move deegree webservices handbook  [documentation]  
(18:12) &lt;log-bot_&gt;deegree3#1596  lgoltz wants to merge 4 commits (205 files) from lat-lon:move_deegree-webservices-handbook-1436  
(18:12) &lt;log-bot_&gt;deegree3#1596  build success at 2024-01-08 19:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1596/8/display/redirect  
(18:14) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1661  
(18:14) &lt;log-bot_&gt;deegree3#1661 NOT-MERGEABLE Added support of patches in DefaultSurface.buildJTSGeometry() (3.5) [enhancement,WFS,core]  
(18:14) &lt;log-bot_&gt;deegree3#1661  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/supportPatchesDefaultSurfaceBuildJtsGeometry-XPLANBOX-2517  
(18:14) &lt;log-bot_&gt;deegree3#1661  build success at 2024-03-05 16:32 see https://buildserver.deegree.org/job/pull-request/job/PR-1661/1/display/redirect  
(18:14) &lt;stenger&gt;+1  
(18:14) &lt;tfr42&gt;+1  
(18:15) &lt;copierrj&gt;+1  
(18:16) &lt;StephanR&gt;+1  
(18:16) &lt;copierrj&gt;merged  
(18:16) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1658 same for main branch (3.6)  
(18:16) &lt;log-bot_&gt;deegree3#1658 Added support of patches in DefaultSurface.buildJTSGeometry() (3.6) [enhancement,WFS,core]  
(18:16) &lt;log-bot_&gt;deegree3#1658  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/supportPatchesDefaultSurfaceBuildJtsGeometry-XPLANBOX-2517  
(18:16) &lt;log-bot_&gt;deegree3#1658  build success at 2024-03-05 16:32 see https://buildserver.deegree.org/job/pull-request/job/PR-1661/1/display/redirect  
(18:17) &lt;stenger&gt;+1  
(18:17) &lt;copierrj&gt;+1  
(18:17) - julianzz98 quit (Quit: Client closed)  
(18:18) &lt;StephanR&gt;+1  
(18:18) &lt;tfr42&gt;+1  
(18:18) &lt;copierrj&gt;merged  
(18:18) &lt;tfr42&gt;Shall we prepare a release 3.5.6 and 3.6  
(18:20) - stenger quit (Quit: Client closed)  
(18:20) - stenger joined  
(18:21) &lt;tfr42&gt;we will prepare a 3.6-PRE1 as   
(18:21) &lt;copierrj&gt;3.6.0-pre1  
(18:21) &lt;copierrj&gt;?  
(18:21) &lt;tfr42&gt;+1  
(18:21) &lt;copierrj&gt;+1  
(18:21) &lt;stenger&gt;+1  
(18:21) &lt;StephanR&gt;+1  
(18:22) &lt;tfr42&gt;Next meeting  
(18:22) &lt;tfr42&gt;in 2 weeks is the FOSSGIS conference  
(18:22) &lt;tfr42&gt;we can meet a week before or later?  
(18:23) &lt;copierrj&gt;27th of March  
(18:23) &lt;tfr42&gt;+1  
(18:23) &lt;stenger&gt;0  
(18:23) &lt;copierrj&gt;17:00-18:00 cet  
(18:23) &lt;tfr42&gt;same time same place  
(18:23) &lt;copierrj&gt;+1  
(18:23) &lt;tfr42&gt;Thank you and talk to you soon  
(18:24) &lt;StephanR&gt;+1  
(18:24) &lt;stenger&gt;Bye  
