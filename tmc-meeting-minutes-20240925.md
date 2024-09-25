# Meeting Minutes 2024-09-25

(17:00) &lt;stenger&gt;Hi  
(17:00) - julianzz98 joined  
(17:00) &lt;julianzz98&gt;hello  
(17:00) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/wud-iweg-mgt  
(17:02) &lt;julianzz98&gt;thanks  
(17:03) &lt;tfr42&gt;Hi  
(17:03) &lt;StephanR&gt;Hi  
(17:06) - copierrj joined  
(17:07) &lt;copierrj&gt;hi  
(17:07) &lt;StephanR&gt;Hi  
(17:07) &lt;StephanR&gt;https://meet.google.com/wud-iweg-mgt  
(17:07) &lt;tfr42&gt;Hello ....  
(17:08) &lt;tfr42&gt;Chat log from last TMC meeting  
(17:08) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240911  
(17:09) &lt;tfr42&gt;Still open is deegree-ogcapi#71 Build and release deegree OGC API v1.3  
(17:11) &lt;tfr42&gt;Pushing docker images to docker hub need rework, see https://github.com/deegree/deegree-ogcapi/pull/119#issuecomment-2318283112  
(17:11) &lt;log-bot_&gt;deegree-ogcapi#119 NOT-MERGEABLE Upgraded github actions to re-enable docker workflow [enhancement,build]  
(17:11) &lt;log-bot_&gt;deegree-ogcapi#119  tfr42 wants to merge 1 commits (3 files) from deegree:fix/updateGHactions  
(17:11) &lt;log-bot_&gt;deegree-ogcapi#119  build success at 2024-04-24 18:03 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-119/1/display/redirect  
(17:14) &lt;tfr42&gt;Still we have some failing PR due to failing integration tests: https://buildserver.deegree.org/view/All/job/pull-request/view/change-requests/  
(17:29) &lt;StephanR&gt;In regarding to our current build issues, looking at the last succesfull builds at https://buildserver.deegree.org/view/deegree-3.6/job/pull-request/job/main/  
(17:31) &lt;StephanR&gt;The last succesful build was #106 at 14.08.2024  
(17:50) &lt;tfr42&gt;While we are waiting for the local builds to get finished to see if we can reproduce the error....   
(17:50) &lt;tfr42&gt;here is a PR for deegree OGC API  
(17:50) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/132  
(17:50) &lt;log-bot_&gt;deegree-ogcapi#132 Improved collections order in HTML by sorting by id [bug]  
(17:50) &lt;log-bot_&gt;deegree-ogcapi#132  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/sortCollections-194  
(17:50) &lt;log-bot_&gt;deegree-ogcapi#132  build success at 2024-09-16 06:49 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-132/1/display/redirect  
(17:52) &lt;stenger&gt;+1  
(17:52) &lt;copierrj&gt;+1  
(17:53) - julianzz7 joined  
(17:53) - julianzz7 quit (Client Quit)  
(17:54) - julianzz76 joined  
(17:54) - julianzz76 quit (Client Quit)  
(17:54) &lt;tfr42&gt;+1  
(17:54) &lt;StephanR&gt;+1  
(17:56) &lt;copierrj&gt;merged  
(17:57) - julianzz98 quit (Ping timeout: 256 seconds)  
(17:59) - julianzz98 joined  
(18:23) &lt;stenger&gt;2024-09-25 18:21:47,502 ERROR o.d.w.s.DefaultWorkspace [qtp1891819462-1792] Unable to build resource RemoteOWSProvider:cascade_utah_geology_wms: Unable to build remote WMS: Error performing GET request on 'https://mrdata.usgs.gov/services/sgmc2?service=WMS&version=1.3.0&request=GetCapabilities': Read timed out  
(18:23) &lt;stenger&gt;2024-09-25 18:21:47,502 ERROR o.d.s.c.DeegreeWorkspaceUpdater [qtp1891819462-1792] Unable to build resource RemoteOWSProvider:cascade_utah_geology_wms: Unable to build remote WMS: Error performing GET request on 'https://mrdata.usgs.gov/services/sgmc2?service=WMS&version=1.3.0&request=GetCapabilities': Read timed out  
(18:23) &lt;stenger&gt;org.deegree.workspace.ResourceInitException: Unable to build resource RemoteOWSProvider:cascade_utah_geology_wms: Unable to build remote WMS: Error performing GET request on 'https://mrdata.usgs.gov/services/sgmc2?service=WMS&version=1.3.0&request=GetCapabilities': Read timed out  
(18:23) &lt;stenger&gt;18:21:48,890 INFO  [SoapUITestCaseRunner] Finished running SoapUI testcase [GetMap], time taken: 469ms, status: FINISHED  
(18:23) &lt;stenger&gt;18:21:48,892 INFO  [SoapUITestCaseRunner] Project [deegree-integration-tests] finished with status [FAILED] in 171621ms  
(18:23) &lt;stenger&gt;[ERROR] java.lang.Exception: TestCase [update] failed without assertions  
(18:26) &lt;tfr42&gt;I reduced the number of build processors for Jenkins from 2 to 1  
(18:27) &lt;tfr42&gt;to ensure that we don't have any interference between the builds  
(18:38) &lt;tfr42&gt;The Remote Service should be replaced  
(18:38) &lt;copierrj&gt;+1  
(18:38) &lt;julianzz98&gt;+1  
(18:38) &lt;StephanR&gt;Next meeting at 2024-10-09 17:00 - 18:00 ?  
(18:38) &lt;copierrj&gt;+1  
(18:38) &lt;julianzz98&gt;+1  
(18:38) &lt;tfr42&gt;+1  
(18:38) &lt;StephanR&gt;+1  
(18:38) &lt;stenger&gt;+1  
(18:45) &lt;tfr42&gt;Thank you  
(18:45) &lt;tfr42&gt;Talk to you in two weeks  
(18:45) &lt;copierrj&gt;bye  
(18:46) &lt;julianzz98&gt;bye  
(18:46) &lt;StephanR&gt;bye  
