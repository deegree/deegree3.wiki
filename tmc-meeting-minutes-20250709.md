# Meeting Minutes 2025-07-09

(17:02) &lt;dstenger&gt;Hi  
(17:02) &lt;StephanR&gt;Hi  
(17:03) &lt;StephanR&gt;https://meet.google.com/jxc-ntip-cws  
(17:04) - julianzz98 joined  
(17:04) &lt;julianzz98&gt;hi  
(17:05) &lt;StephanR&gt;Hi  
(17:05) &lt;StephanR&gt;https://meet.google.com/jxc-ntip-cws  
(17:08) - copierrj joined  
(17:08) &lt;copierrj&gt;hi  
(17:08) &lt;StephanR&gt;hi  
(17:08) &lt;StephanR&gt;https://meet.google.com/jxc-ntip-cws  
(17:09) &lt;tfr42&gt;Hi and welcome to our TMC meeting  
(17:09) &lt;tfr42&gt;Let's have a look on the chat log of last meeting  
(17:09) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250625  
(17:10) &lt;tfr42&gt;Any open taks?  
(17:11) &lt;tfr42&gt;OK, then lets collect the topics for todays meeting:  
(17:11) &lt;copierrj&gt;1) DOI for deegree?  
(17:11) &lt;copierrj&gt;2) possible dependency issue  
(17:11) &lt;tfr42&gt;3) Code Sprint 2025  
(17:12) &lt;StephanR&gt;4) pull requests targeting milestone 3.6  
(17:12) &lt;tfr42&gt;4) Open PR for deegree webservices 3.5 and ogcapi  
(17:12) &lt;tfr42&gt;Anything else?  
(17:13) &lt;tfr42&gt;Let's start with 1) DOI  
(17:13) &lt;StephanR&gt;related issue https://github.com/deegree/deegree3/issues/1433  
(17:19) &lt;tfr42&gt;Volunteers are welcome. I can offer to get an official DOI   
(17:21) &lt;tfr42&gt;OK, then let's move on  
(17:22) &lt;tfr42&gt;2) Dependencies  
(17:24) &lt;tfr42&gt;There have been issues reported that deegree needs external dependencies, such as references to OSGeo repo.  
(17:25) &lt;tfr42&gt;The GH action is building without any proxy or cache from scratch.  
(17:27) &lt;tfr42&gt;Seems to be an issue related to an internal "settings.xml" which uses a mirror or so. deegree requires at least OSGeo repo and geotools. Additionally for oracle private 3rd party libs are required. These are not public.  
(17:29) &lt;tfr42&gt;Let's continue with topic 3) Code Sprint in 2025  
(17:30) &lt;tfr42&gt;We have some budget left from last year. We can meet this year.   
(17:32) &lt;tfr42&gt;Shall we meet  for 3 days?  
(17:32) &lt;tfr42&gt;October is the preferred time slot  
(17:33) &lt;tfr42&gt;Who can set up a doodle?  
(17:34) &lt;StephanR&gt;Meeting for 3 or 2 days in cotober should be fine  
(17:34) &lt;tfr42&gt;Wednesday, Thursday and Friday are prefered  
(17:35) &lt;tfr42&gt;Possible Venues: LinuxHotel, UPH in Essen, BaseCamp in DO  
(17:36) &lt;tfr42&gt;If you have any other places .... please post it to the chat  
(17:37) &lt;StephanR&gt;Should we aim for 15-17 or 22-24 of october?  
(17:37) &lt;julianzz98&gt;https://nuudel.digitalcourage.de/  
(17:37) &lt;tfr42&gt;+1  
(17:37) &lt;dstenger&gt;+1  
(17:37) &lt;copierrj&gt;+1  
(17:37) &lt;StephanR&gt;+1  
(17:39) &lt;julianzz98&gt;+1  
(17:39) &lt;tfr42&gt;4) pull requests targeting milestone 3.6  
(17:39) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1836  
(17:40) &lt;tfr42&gt;Related issue https://github.com/deegree/deegree3/issues/1681  
(17:41) - log-bot joined  
(17:41) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1836  
(17:41) &lt;log-bot&gt;deegree3#1836 Changed dependencies for imageio-ext with JAXB 4.0 support to custom deegree build [bug,WMS,dependencies,core]  
(17:41) &lt;log-bot&gt;deegree3#1836  tfr42 wants to merge 1 commits (4 files) from lat-lon:fix/switchimageio-ext-1681  
(17:41) &lt;log-bot&gt;deegree3#1836  build success at 2025-07-03 17:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1836/1/display/redirect  
(17:43) &lt;dstenger&gt;https://github.com/deegree/imageio-ext/commits/feature/jakartaApiSupport-326  
(17:43) &lt;tfr42&gt;and as soon as the upstream project is ready we will change back   
(17:43) &lt;tfr42&gt;documented in issue https://github.com/deegree/deegree3/issues/1837  
(17:43) &lt;log-bot&gt;deegree3#1837 Change imageio-ext dependencies back to upstream project as soon as JAXB 4.0 API is supported [dependencies,core]  
(17:43) &lt;log-bot&gt;deegree3#1837  tfr42 opened this issue on 2025-07-03 17:32 * updated 2025-07-03 17:38 * 0 comments  
(17:44) &lt;dstenger&gt;+1  
(17:44) &lt;julianzz98&gt;+1  
(17:44) &lt;copierrj&gt;+1  
(17:44) &lt;tfr42&gt;+1  
(17:45) &lt;StephanR&gt;+1  
(17:48) &lt;copierrj&gt;merged  
(17:48) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1838  
(17:48) &lt;log-bot&gt;deegree3#1838 Upgraded maven dependencies and plugins to latest version  [dependencies]  
(17:48) &lt;log-bot&gt;deegree3#1838  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/upgradePluginsAndDependencies-XPLANBOX-4077  
(17:48) &lt;log-bot&gt;deegree3#1838  build success at 2025-07-07 06:34 see https://buildserver.deegree.org/job/pull-request/job/PR-1838/1/display/redirect  
(17:48) &lt;dstenger&gt;+1  
(17:49) &lt;tfr42&gt;+1  
(17:49) &lt;StephanR&gt;+1  
(17:49) &lt;copierrj&gt;+1  
(17:49) &lt;julianzz98&gt;+1  
(17:49) &lt;copierrj&gt;merged  
(17:51) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1833  
(17:51) &lt;log-bot&gt;deegree3#1833 Fixes GFI on a group layers if one of the sub layers is not queryable (3.6)  
(17:51) &lt;log-bot&gt;deegree3#1833  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/gfiOnGroupLayer-539-1822-3.6  
(17:51) &lt;log-bot&gt;deegree3#1833  build success at 2025-07-09 14:34 see https://buildserver.deegree.org/job/pull-request/job/PR-1833/2/display/redirect  
(17:51) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1834  
(17:51) &lt;log-bot&gt;deegree3#1834 Fixes GFI on a group layers if one of the sub layers is not queryable (3.5)  
(17:51) &lt;log-bot&gt;deegree3#1834  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/gfiOnGroupLayer-539-1822  
(17:51) &lt;log-bot&gt;deegree3#1834  build success at 2025-07-09 12:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1834/2/display/redirect  
(18:03) &lt;dstenger&gt;0 (further testing needs to be done)  
(18:04) &lt;tfr42&gt;Let's postpone this PR to the next meeting. It would be ok to integrate later into the 3.6 line.  
(18:10) &lt;tfr42&gt;Any update on https://github.com/deegree/deegree3/pull/1830  
(18:10) &lt;julianzz98&gt;I will be doing further testing!  
(18:10) &lt;log-bot&gt;deegree3#1830 Allow export of multiple geometry properties in GeoJSON (3.6) [bug,needs discussion,WFS]  
(18:10) &lt;log-bot&gt;deegree3#1830  lgoltz wants to merge 1 commits (4 files) from lat-lon:fix/handleMultipleGeoemtriesInJsonExport-501-3.6  
(18:10) &lt;log-bot&gt;deegree3#1830  build success at 2025-06-26 16:34 see https://buildserver.deegree.org/job/pull-request/job/PR-1830/4/display/redirect  
(18:18) &lt;tfr42&gt;+1 (same for backport https://github.com/deegree/deegree3/pull/1831)  
(18:18) &lt;log-bot&gt;deegree3#1831 Extending the API to allow export of multiple geometry properties in GeoJSON for ogcapi (3.5) [bug,needs discussion,OGCAPI]  
(18:18) &lt;log-bot&gt;deegree3#1831  lgoltz wants to merge 1 commits (4 files) from lat-lon:fix/handleMultipleGeoemtriesInJsonExport-501  
(18:18) &lt;log-bot&gt;deegree3#1831  build success at 2025-06-27 10:37 see https://buildserver.deegree.org/job/pull-request/job/PR-1831/6/display/redirect  
(18:18) &lt;copierrj&gt;+1  
(18:18) &lt;julianzz98&gt;+1 to merge both  
(18:18) &lt;dstenger&gt;+1 for both  
(18:18) &lt;StephanR&gt;+1 (as the default behaivior isn't change for wfs on both versions)  
(18:20) &lt;copierrj&gt;both merged  
(18:21) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/163  
(18:21) &lt;log-bot&gt;deegree-ogcapi#163 Fixed filter condition when query property is not available [bug]  
(18:21) &lt;log-bot&gt;deegree-ogcapi#163  lgoltz wants to merge 1 commits (3 files) from lat-lon:fix/throwExceptionIfPropertyIsNotSupported-582  
(18:21) &lt;log-bot&gt;deegree-ogcapi#163  build success at 2025-07-07 14:20 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-163/1/display/redirect  
(18:38) &lt;tfr42&gt;Let's postpone this PR to the next meeting  
(18:38) &lt;tfr42&gt;Next Meeting in 2 weeks  
(18:38) &lt;julianzz98&gt;+1  
(18:39) &lt;tfr42&gt;I won't be available (I am on vacations)  
(18:40) &lt;StephanR&gt;+1  
(18:40) &lt;dstenger&gt;+1  
(18:40) &lt;copierrj&gt;+1  
(18:40) &lt;copierrj&gt;I'll send an e-mail if I'm not able to join  
(18:41) &lt;julianzz98&gt;ok  
(18:41) &lt;julianzz98&gt;nice, goodbye and see u next week :)!  
(18:41) &lt;copierrj&gt;bye  
(18:41) &lt;tfr42&gt;Bye  
(18:41) &lt;StephanR&gt;bye  
(18:42) &lt;dstenger&gt;Just for the protocol: Next meeting will be on 2025-07-23 at 17:00  
(18:43) &lt;dstenger&gt;Bye  
