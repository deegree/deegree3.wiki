# TMC Meeting Minutes 2022-12-21

(17:00) &lt;tfr42[m]&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:01) - stenger joined  
(17:01) &lt;stenger&gt;Hi  
(17:01) &lt;stenger&gt;Hi  
(17:01) - tfr joined  
(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/vgk-bdcx-uwq  
(17:05) - copierrj joined  
(17:05) &lt;copierrj&gt;hi  
(17:05) &lt;StephanR&gt;Hi  
(17:05) &lt;StephanR&gt;https://meet.google.com/vgk-bdcx-uwq  
(17:05) &lt;StephanR&gt;Meeting Minutes from last week https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20221214  
(17:06) &lt;StephanR&gt;Meeting Minutes from two weeks ago https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20221207  
(17:09) &lt;tfr&gt;There are no open actions from last meetings.  
(17:09) &lt;tfr&gt;So we can proceed. OK?  
(17:10) &lt;copierrj&gt;+1  
(17:10) &lt;StephanR&gt;+1  
(17:10) &lt;tfr&gt;Let's review the open PR for version 3.5  
(17:10) &lt;stenger&gt;+1  
(17:10) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1438  
(17:10) &lt;log-bot&gt;deegree3#1438 Use official jgridshift version with patch [in progress,dependencies]  
(17:10) &lt;log-bot&gt;deegree3#1438  dstenger wants to merge 3 commits (3 files) from lat-lon:officialJgridshift-8613-1233  
(17:10) &lt;log-bot&gt;deegree3#1438  build error at 2022-12-14 18:18 see https://buildserver.deegree.org/job/pull-request/job/PR-1438/3/display/redirect  
(17:16) &lt;tfr&gt;I do propose to leave it without milestone but try to integrate it in one of the next bugfix releases.  
(17:17) &lt;stenger&gt;+1  
(17:17) &lt;StephanR&gt;+1  
(17:17) &lt;copierrj&gt;+1  
(17:17) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1437  
(17:17) &lt;log-bot&gt;deegree3#1437 Add support for GeoPackage to deegree [feature,in progress,WFS,WMS,WMTS,console,schema change]  
(17:17) &lt;log-bot&gt;deegree3#1437  tfr42 wants to merge 18 commits (29 files) from lat-lon:deegree-gpkg-3.4  
(17:17) &lt;log-bot&gt;deegree3#1437  build success at 2022-12-14 18:41 see https://buildserver.deegree.org/job/pull-request/job/PR-1437/4/display/redirect  
(17:17) &lt;tfr&gt;I do propose to move this PR to milestone 3.6  
(17:24) &lt;stenger&gt;+1  
(17:24) &lt;copierrj&gt;+1  
(17:24) &lt;StephanR&gt;+1  
(17:24) &lt;tfr&gt;+1  
(17:25) &lt;copierrj&gt;for reference some notes about how sqlite-jdbc packages the native code: https://github.com/xerial/sqlite-jdbc#how-does-sqlitejdbc-work  
(17:25) &lt;tfr&gt;Ok, moved to milestone 3.6  
(17:28) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1180  
(17:28) &lt;log-bot&gt;deegree3#1180 Added ApiKey/Token authentication [enhancement,needs discussion,CI failing,OGCAPI,rest-api]  
(17:28) &lt;log-bot&gt;deegree3#1180  dstenger wants to merge 5 commits (4 files) from lat-lon:rest-api-token-auth-issue-dee-140-PR92  
(17:28) &lt;log-bot&gt;deegree3#1180  build error at 2022-12-14 18:51 see https://buildserver.deegree.org/job/pull-request/job/PR-1180/82/display/redirect  
(17:31) - stenger quit (Ping timeout: 260 seconds)  
(17:43) &lt;tfr&gt;This PR shall be part of 3.5 but requires documentation and shall support web.xml and api token authorization for deegree webservices and deegree OGC API webapps.  
(17:48) &lt;tfr&gt;The implementation for deegree OGC API implementation can support Java-based configuration of the web app.  
(17:48) &lt;copierrj&gt;+1  
(17:48) &lt;StephanR&gt;+1  
(17:48) &lt;tfr&gt;+1  
(17:49) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1291  
(17:49) &lt;log-bot&gt;deegree3#1291 Acceleration of batch import jobs by enabling the use of sql batch operations [enhancement,needs discussion,hard,tools]  
(17:49) &lt;log-bot&gt;deegree3#1291  stephanr wants to merge 1 commits (5 files) from gritGmbH:enhancement/optimize-batch-load  
(17:49) &lt;log-bot&gt;deegree3#1291  build success at 2022-12-14 18:41 see https://buildserver.deegree.org/job/pull-request/job/PR-1291/33/display/redirect  
(18:05) &lt;StephanR&gt;Side note for deegree3#1180 see issue on https://github.com/deegree/deegree-ogcapi/issues/70  
(18:05) &lt;log-bot&gt;deegree-ogcapi#70 Provide a safe configuration for the REST API by default [bug]  
(18:05) &lt;log-bot&gt;deegree-ogcapi#70  stephanr opened this issue on 2022-12-21 17:04 * updated 2022-12-21 17:04 * 0 comments  
(18:18) &lt;StephanR&gt;My suggestion would be to leave a comment in the pull request that the PR in the current state is too special. However, it would still be appreciated to keep opther fixes beside the SQL batching optimizations.  
(18:18) &lt;tfr&gt;OK   
(18:18) &lt;tfr&gt;Looking forward to see the PR  
(18:19) &lt;tfr&gt;Next meeting will be the 11th of January 2023, 17:00-1800 CET.  
(18:19) &lt;copierrj&gt;+1  
(18:19) &lt;StephanR&gt;+1  
(18:19) &lt;tfr&gt;+1  
(18:20) &lt;tfr&gt;Have a nice holiday break and see you next year!  
(18:20) &lt;tfr&gt;bye  
(18:20) &lt;copierrj&gt;bye  
(18:20) &lt;StephanR&gt;bye  
