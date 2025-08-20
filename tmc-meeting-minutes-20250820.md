# Meeting Minutes 2025-08-20

(17:01) &lt;StephanR&gt;Hi  
(17:02) &lt;tfr42&gt;Hi  
(17:03) - julianzz83 joined  
(17:03) &lt;julianzz83&gt;hi?  
(17:03) &lt;StephanR&gt;Hi  
(17:03) &lt;StephanR&gt;https://meet.google.com/dvc-pbbt-vkr  
(17:04) - dirk66 joined  
(17:04) &lt;dirk66&gt;Hi  
(17:04) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/dvc-pbbt-vkr  
(17:04) - julianzz98 quit (Ping timeout: 250 seconds)  
(17:06) &lt;tfr42&gt;Welcome to our deegree TMC meeting  
(17:06) - julianzz83 quit (Client Quit)  
(17:06) - julianzz98 joined  
(17:06) &lt;tfr42&gt;The chat log from last TMC Meeting  
(17:07) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250806  
(17:07) &lt;tfr42&gt;Any open tasks  
(17:09) - julianzz47 joined  
(17:09) - julianzz47 quit (Client Quit)  
(17:09) &lt;tfr42&gt;Open tasks:  
(17:09) &lt;tfr42&gt;- Release deegree ogcapi v1.3.8  
(17:10) - julianzz31 joined  
(17:10) &lt;tfr42&gt;- request for funding (code sprint 2025)  
(17:11) &lt;tfr42&gt;Release https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-1.3.8 has been created,tested and published.  
(17:11) - julianzz98 quit (Ping timeout: 250 seconds)  
(17:12) &lt;tfr42&gt;funding request is still pending. It is on my task list  
(17:14) &lt;tfr42&gt;The prefered location is the Base Stack in Dortmund, Germany. The reservation request is also pending.  
(17:14) &lt;tfr42&gt;What is on our agenda for today?  
(17:14) - copierrj joined  
(17:14) &lt;dirk66&gt;- PRs to be included in degree 3.6 and final decision if release can be created  
(17:14) &lt;copierrj&gt;hi  
(17:15) &lt;dirk66&gt;https://meet.google.com/dvc-pbbt-vkr  
(17:15) &lt;dirk66&gt;- PRs for deegree-ogcapi  
(17:16) &lt;dirk66&gt;- PRs for deegree 3.5 if there is not final vote for deegree 3.6  
(17:16) &lt;StephanR&gt;- BaseStack Gaming Dortmund has closed see https://basestack.gg/dortmund/ maybe the Co-Working is now part of the Hotel https://basestack.gg/dortmund/  
(17:19) &lt;tfr42&gt;Main goal of today is to get 3.6 done: https://github.com/deegree/deegree3/milestone/68  
(17:19) &lt;dirk66&gt;Lets start with related PRs  
(17:20) &lt;dirk66&gt;https://github.com/deegree/deegree3/pull/1849  
(17:20) &lt;log-bot&gt;deegree3#1849 Fixes nil properties in GeoJSON (3.6) [bug,WFS,OGCAPI,core]  
(17:20) &lt;log-bot&gt;deegree3#1849  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/nilPropertiesGeoJson-512-3.6  
(17:20) &lt;log-bot&gt;deegree3#1849  build success at 2025-08-06 14:56 see https://buildserver.deegree.org/job/pull-request/job/PR-1849/1/display/redirect  
(17:23) &lt;dirk66&gt;We decided to skip the pull request as there will most likely be a follow up. It is tagged with 3.6.1  
(17:24) &lt;dirk66&gt;https://github.com/deegree/deegree3/pull/1856  
(17:24) &lt;log-bot&gt;deegree3#1856 Fix GetFeatureInfo on SHP datasource [bug,WMS]  
(17:24) &lt;log-bot&gt;deegree3#1856  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/gfiShp-1854  
(17:24) &lt;log-bot&gt;deegree3#1856  build success at 2025-08-20 14:44 see https://buildserver.deegree.org/job/pull-request/job/PR-1856/1/display/redirect  
(17:25) &lt;dirk66&gt;Background is test for https://github.com/deegree/deegree3/pull/1833  
(17:25) &lt;log-bot&gt;deegree3#1833 CLOSED NOT-MERGEABLE Fixes GFI on a group layers if one of the sub layers is not queryable (3.6) [bug,WMS]  
(17:25) &lt;log-bot&gt;deegree3#1833  lgoltz wants to merge 2 commits (1 files) from lat-lon:fix/gfiOnGroupLayer-539-1822-3.6  
(17:25) &lt;log-bot&gt;deegree3#1833  build success at 2025-07-23 11:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1833/6/display/redirect  
(17:26) &lt;dirk66&gt;New issue was created: https://github.com/deegree/deegree3/issues/1854  
(17:26) &lt;log-bot&gt;deegree3#1854 GetFeatureInfo information is missing when using utah workspace [bug,WMS]  
(17:26) &lt;log-bot&gt;deegree3#1854  dstenger opened this issue on 2025-08-20 12:28 * updated 2025-08-20 13:13 * 1 comments  
(17:27) &lt;julianzz31&gt;+1  
(17:28) &lt;copierrj&gt;+1  
(17:28) &lt;tfr42&gt;+1  
(17:28) &lt;StephanR&gt;+1  
(17:28) &lt;dirk66&gt;+1  
(17:28) &lt;copierrj&gt;merged  
(17:29) &lt;dirk66&gt;https://github.com/deegree/deegree3/pull/1852  
(17:29) &lt;log-bot&gt;deegree3#1852 Fix WKT geometry transformation in GeoJSON for non-default CRS requests (3.6) [enhancement,OGCAPI]  
(17:29) &lt;log-bot&gt;deegree3#1852  julianzz98 wants to merge 1 commits (3 files) from lat-lon:feature/transformWktGeomInGeoJson-703-3.6  
(17:29) &lt;log-bot&gt;deegree3#1852  build success at 2025-08-20 12:45 see https://buildserver.deegree.org/job/pull-request/job/PR-1852/1/display/redirect  
(17:30) &lt;julianzz31&gt;+1  
(17:31) &lt;dirk66&gt;+1  
(17:31) &lt;StephanR&gt;+1  
(17:32) &lt;copierrj&gt;+1  
(17:32) &lt;tfr42&gt;+1  
(17:33) &lt;copierrj&gt;3.6 PR merged  
(17:33) &lt;dirk66&gt;https://github.com/deegree/deegree3/pull/1853  
(17:33) &lt;log-bot&gt;deegree3#1853 Fix WKT geometry transformation in GeoJSON for non-default CRS requests (3.5) [enhancement,OGCAPI]  
(17:33) &lt;log-bot&gt;deegree3#1853  julianzz98 wants to merge 1 commits (3 files) from lat-lon:feature/transformWktGeomInGeoJson-703-3.5  
(17:33) &lt;log-bot&gt;deegree3#1853  build success at 2025-08-20 12:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1853/1/display/redirect  
(17:33) &lt;copierrj&gt;+1  
(17:33) &lt;tfr42&gt;Backport for 3.5  
(17:34) &lt;tfr42&gt;+1  
(17:34) &lt;StephanR&gt;+1  
(17:34) &lt;dirk66&gt;+1  
(17:34) &lt;julianzz31&gt;+1  
(17:34) &lt;copierrj&gt;merged  
(17:34) &lt;dirk66&gt;https://github.com/deegree/deegree3/pull/1848  
(17:34) &lt;log-bot&gt;deegree3#1848 Set schema references to version 3.6 [blocks release]  
(17:34) &lt;log-bot&gt;deegree3#1848  dstenger wants to merge 1 commits (324 files) from lat-lon:fix/setSchemaReferencesTo36  
(17:34) &lt;log-bot&gt;deegree3#1848  build success at 2025-08-06 14:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1848/1/display/redirect  
(17:37) - dstenger joined  
(17:37) - dirk66 quit (Quit: Client closed)  
(17:39) &lt;julianzz31&gt;+1  
(17:39) &lt;copierrj&gt;+1  
(17:39) &lt;dstenger&gt;+1 (if release is created)  
(17:39) &lt;tfr42&gt;+1  
(17:39) &lt;StephanR&gt;+1 (if release will be done)  
(17:40) &lt;copierrj&gt;merged  
(17:41) &lt;tfr42&gt;Let's decide on issue https://github.com/deegree/deegree3/issues/1825  
(17:41) &lt;log-bot&gt;deegree3#1825 Announcement of End of Community Support for deegree 3.5.x [TMC discussion,website]  
(17:41) &lt;log-bot&gt;deegree3#1825  tfr42 opened this issue on 2025-06-13 09:56 * updated 2025-08-20 15:20 * 0 comments  
(17:46) &lt;tfr42&gt;I do propose th announce the 2025-11-20 as the end of live date for the 3.5 line.  
(17:47) &lt;dstenger&gt;+1  
(17:48) - dstenger63 joined  
(17:49) &lt;copierrj&gt;+1  
(17:49) &lt;tfr42&gt;+1  
(17:49) &lt;StephanR&gt;+1  
(17:51) - dstenger quit (Ping timeout: 250 seconds)  
(17:52) &lt;julianzz31&gt;+1  
(17:53) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1464  
(17:53) &lt;log-bot&gt;deegree3#1464 Preparing next release version (deegree webservices 3.6) [needs discussion,TMC discussion]  
(17:53) &lt;log-bot&gt;deegree3#1464  tfr42 opened this issue on 2023-02-01 17:35 * updated 2025-08-20 15:20 * 18 comments  
(17:53) &lt;tfr42&gt;Your votes please for releasing 3.6.0 today  
(17:53) &lt;copierrj&gt;+1  
(17:53) &lt;StephanR&gt;+1 (as only post release tasks are left)  
(17:53) &lt;tfr42&gt;+1  
(17:54) &lt;dstenger63&gt;+1  
(17:54) &lt;julianzz31&gt;+1  
(17:54) &lt;tfr42&gt;Ok, thanks  
(17:54) &lt;StephanR&gt;Great !  
(17:54) &lt;tfr42&gt;Yeah, finally we get it done...  
(17:54) &lt;tfr42&gt;I will run the release job after the meeting  
(17:58) &lt;dstenger63&gt;https://github.com/deegree/deegree3/pull/1855  
(17:58) &lt;log-bot&gt;deegree3#1855 Fix external URL of soapwms schema (3.5) [bug,WMS]  
(17:58) &lt;log-bot&gt;deegree3#1855  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/soapwms-xsd-location-3.5  
(17:58) &lt;log-bot&gt;deegree3#1855  build success at 2025-08-20 14:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1855/1/display/redirect  
(17:58) &lt;julianzz31&gt;+1  
(17:58) &lt;tfr42&gt;+1  
(17:58) &lt;dstenger63&gt;+1  
(17:58) &lt;copierrj&gt;+1  
(17:59) &lt;StephanR&gt;+1  
(17:59) &lt;copierrj&gt;merged  
(18:02) &lt;julianzz31&gt;https://github.com/deegree/deegree-ogcapi/pull/160  
(18:02) &lt;log-bot&gt;deegree-ogcapi#160 Implemented support for multiple geometries [bug,inProgress]  
(18:02) &lt;log-bot&gt;deegree-ogcapi#160  lgoltz wants to merge 4 commits (11 files) from lat-lon:feature/supportOfMultipleGeometries-501  
(18:02) &lt;log-bot&gt;deegree-ogcapi#160  build success at 2025-08-19 06:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-160/9/display/redirect  
(18:03) &lt;julianzz31&gt;+1  
(18:03) &lt;copierrj&gt;+1  
(18:03) &lt;tfr42&gt;+1  
(18:03) &lt;dstenger63&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) &lt;copierrj&gt;merged  
(18:05) &lt;dstenger63&gt;https://github.com/deegree/deegree-ogcapi/pull/163  
(18:05) &lt;log-bot&gt;deegree-ogcapi#163 Fixed filter condition when query property is not available [bug,inProgress]  
(18:05) &lt;log-bot&gt;deegree-ogcapi#163  lgoltz wants to merge 3 commits (8 files) from lat-lon:fix/throwExceptionIfPropertyIsNotSupported-582  
(18:05) &lt;log-bot&gt;deegree-ogcapi#163  build success at 2025-08-08 14:52 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-163/6/display/redirect  
(18:06) &lt;tfr42&gt;+1  
(18:06) &lt;dstenger63&gt;+1  
(18:06) &lt;julianzz31&gt;+1  
(18:07) &lt;copierrj&gt;+1  
(18:12) &lt;StephanR&gt;+1  
(18:12) &lt;copierrj&gt;merged  
(18:12) &lt;dstenger63&gt;https://github.com/deegree/deegree-ogcapi/pull/170  
(18:12) &lt;log-bot&gt;deegree-ogcapi#170 Support simple XSD types as queryable [enhancement]  
(18:12) &lt;log-bot&gt;deegree-ogcapi#170  julianzz98 wants to merge 4 commits (8 files) from lat-lon:feature/supportSimpleXsdTypesAsQueryable-701  
(18:12) &lt;log-bot&gt;deegree-ogcapi#170  build success at 2025-08-20 14:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-170/1/display/redirect  
(18:20) &lt;StephanR&gt;+1  
(18:20) &lt;julianzz31&gt;+1  
(18:20) &lt;dstenger63&gt;+1  
(18:20) &lt;copierrj&gt;+1  
(18:20) &lt;tfr42&gt;+1  
(18:22) &lt;copierrj&gt;merged  
(18:23) &lt;tfr42&gt;Thank you. The 3 merged PR shall go into a bugfix release  
(18:23) &lt;tfr42&gt;Shall we release 1.3.9  
(18:23) &lt;copierrj&gt;+1  
(18:23) &lt;dstenger63&gt;+1  
(18:23) &lt;tfr42&gt;+1  
(18:23) &lt;StephanR&gt;+1  
(18:23) &lt;julianzz31&gt;+1  
(18:24) &lt;tfr42&gt;Shall we release 3.5.16?  
(18:24) &lt;dstenger63&gt;+1  
(18:24) &lt;StephanR&gt;+1  
(18:24) &lt;copierrj&gt;+1  
(18:24) &lt;tfr42&gt;+1  
(18:24) &lt;tfr42&gt;Ok, thanks  
(18:24) &lt;tfr42&gt;When to meet next?  
(18:24) &lt;tfr42&gt;in 2 Weeks? 3rd of Sep?  
(18:25) &lt;copierrj&gt;+1  
(18:25) &lt;tfr42&gt;2025-09-03 1700-1800  
(18:25) &lt;tfr42&gt;+1  
(18:25) &lt;julianzz31&gt;-1  
(18:25) &lt;dstenger63&gt;+1  
(18:25) &lt;StephanR&gt;+1 / 0  
(18:27) &lt;tfr42&gt;Great ... then see you in 2 weeks. Bye  
(18:27) &lt;copierrj&gt;bye  
(18:27) &lt;dstenger63&gt;Bye  
(18:28) &lt;julianzz31&gt;bye  

