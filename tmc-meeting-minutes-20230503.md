# TMC Meeting Minutes 2023-05-03

(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;stenger&gt;Hi  
(17:01) - copierrj joined  
(17:01) &lt;copierrj&gt;hi  
(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/ivm-iysh-bae  
(17:02) - tfr42 joined  
(17:02) - tfr joined  
(17:02) - Kate4 joined  
(17:03) &lt;stenger&gt;https://meet.google.com/ivm-iysh-bae  
(17:04) &lt;tfr&gt;Hi everybody  
(17:04) &lt;tfr&gt;What do we have on our agenda for today?  
(17:04) &lt;StephanR&gt;Meeting notes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230419  
(17:05) &lt;stempler&gt;Open deegree-ogcapi Pull Requests  
(17:06) &lt;tfr&gt;Code Sprint next week  
(17:06) &lt;tfr&gt;Pull requests for infrastructure  
(17:10) &lt;tfr&gt;Code Sprint in Essen will take place from Thursday to Saturday next week  
(17:10) &lt;tfr&gt;Additional founding request has been sent to FOSSGIS - https://www.fossgis.de/wiki/F%C3%B6rderantr%C3%A4ge/deegree_Code_Sprint_2023  
(17:11) &lt;tfr&gt;Wiki page updated https://github.com/deegree/deegree3/wiki/CodeSprint_20230511_UPH  
(17:13) &lt;tfr&gt;Let's start with the PR for OGC API  
(17:13) &lt;stempler&gt;https://github.com/deegree/deegree-ogcapi/pull/93  
(17:13) &lt;log-bot&gt;deegree-ogcapi#93 Support configuring additional links for collections [enhancement]  
(17:13) &lt;log-bot&gt;deegree-ogcapi#93  stempler wants to merge 3 commits (9 files) from wetransform-os:pr/configure-links  
(17:17) &lt;stenger&gt;For the protocol: deegree webservices 3.5 and deegree ogcapi 1.3 were updated on the deegree cite server, all OGC CITE tests were executed successfully and compliance renewal of reference implementation is in work.  
(17:18) &lt;copierrj&gt;+1  
(17:19) &lt;StephanR&gt;+1  
(17:20) &lt;tfr&gt;+1  
(17:22) &lt;tfr&gt;an example in the workspace for OGC API would be nice https://github.com/deegree/deegree-workspaces/tree/main/ogcapi-workspace  
(17:22) &lt;stenger&gt;+1  
(17:23) &lt;copierrj&gt;emrged  
(17:23) &lt;copierrj&gt;merged  
(17:23) &lt;stempler&gt;https://github.com/deegree/deegree-ogcapi/pull/80  
(17:23) &lt;log-bot&gt;deegree-ogcapi#80 NOT-MERGEABLE feat: add "openapi" alias for api endpoint [enhancement]  
(17:23) &lt;log-bot&gt;deegree-ogcapi#80  stempler wants to merge 2 commits (3 files) from wetransform-os:pr/openapi-alias  
(17:29) &lt;stenger&gt;+1  
(17:29) &lt;tfr&gt;+1  
(17:29) &lt;StephanR&gt;+1  
(17:29) &lt;copierrj&gt;0  
(17:30) &lt;copierrj&gt;merged  
(17:30) &lt;stempler&gt;https://github.com/deegree/deegree-ogcapi/pull/82  
(17:30) &lt;log-bot&gt;deegree-ogcapi#82 NOT-MERGEABLE feat: serve OpenAPI description also as YAML [enhancement]  
(17:30) &lt;log-bot&gt;deegree-ogcapi#82  stempler wants to merge 3 commits (8 files) from wetransform-os:pr/openapi-yaml  
(17:31) &lt;copierrj&gt;merge conflict  
(17:34) &lt;tfr&gt;https://github.com/stefanbirkner/system-rules/blob/master/LICENSE needs a review if it is compliant to the project guidelines  
(17:35) &lt;tfr&gt;it is a test dependency which might be ok since we do not redistribute that library   
(17:36) - Kate4 quit (Quit: Client closed)  
(17:36) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/14422c86d81efd9467f3f76eb7a32224d9188596/deegree-core/deegree-core-coverage/src/test/java/org/deegree/coverage/raster/cache/TestRasterCache.java  
(17:37) &lt;StephanR&gt;In General it can be done in Before/After with:  
(17:37) &lt;StephanR&gt; TunableParameter.resetCache();  
(17:37) &lt;StephanR&gt;        System.setProperty( RasterCache.DEF_RASTER_CACHE_MEM_SIZE, "4m" );  
(17:38) &lt;stempler&gt;https://github.com/deegree/deegree-ogcapi/pull/94  
(17:38) &lt;log-bot&gt;deegree-ogcapi#94 NOT-MERGEABLE Dockerfile health check fix and small improvements [build]  
(17:38) &lt;log-bot&gt;deegree-ogcapi#94  stempler wants to merge 2 commits (3 files) from wetransform-os:pr/fix-docker-healthcheck  
(17:38) &lt;log-bot&gt;deegree-ogcapi#94  build success at 2023-04-12 12:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-94/1/display/redirect  
(17:43) &lt;tfr&gt;+1  
(17:43) &lt;StephanR&gt;+1  
(17:43) &lt;stenger&gt;+1  
(17:43) &lt;copierrj&gt;+1  
(17:45) &lt;copierrj&gt;merged  
(17:46) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/pull/95  
(17:46) &lt;log-bot&gt;deegree-ogcapi#95 NOT-MERGEABLE Fix link relation type to OpenAPI specification [bug]  
(17:46) &lt;log-bot&gt;deegree-ogcapi#95  julianzz98 wants to merge 2 commits (3 files) from lat-lon:serviceDoc-163-8876  
(17:46) &lt;log-bot&gt;deegree-ogcapi#95  build success at 2023-04-19 16:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-95/1/display/redirect  
(17:47) &lt;stenger&gt;https://docs.ogc.org/is/17-069r3/17-069r3.html#_conformance_class_openapi_3_0  
(17:47) &lt;stenger&gt;Abstract test 40  
(17:48) &lt;tfr&gt;+1  
(17:48) &lt;StephanR&gt;+1  
(17:48) &lt;stenger&gt;+1  
(17:49) &lt;copierrj&gt;+1  
(17:49) &lt;copierrj&gt;merged  
(17:49) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/pull/96  
(17:49) &lt;log-bot&gt;deegree-ogcapi#96 Add itemType in collection HTML [enhancement]  
(17:49) &lt;log-bot&gt;deegree-ogcapi#96  julianzz98 wants to merge 1 commits (1 files) from lat-lon:itemType-165-8877  
(17:49) &lt;log-bot&gt;deegree-ogcapi#96  build success at 2023-04-19 16:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-96/1/display/redirect  
(17:50) &lt;copierrj&gt;+1  
(17:50) &lt;tfr&gt;+1  
(17:50) &lt;StephanR&gt;+1  
(17:50) &lt;stenger&gt;+1  
(17:50) &lt;copierrj&gt;merged  
(17:51) &lt;tfr&gt;I have to leave now  
(17:51) - copierrj quit (Quit: Client closed)  
(17:51) &lt;tfr&gt;See you all in Essen next week on Thursday in the UPH  
(17:51) &lt;tfr&gt;We will start at 10:00 CEST  
(17:52) - copierrj joined  
(17:52) &lt;copierrj&gt;bye  
(17:52) &lt;StephanR&gt;bye  
(17:52) - copierrj quit (Client Quit)  
(17:52) &lt;stempler&gt;Bye  
(17:53) - stempler left  
(17:53) &lt;stenger&gt;Bye  