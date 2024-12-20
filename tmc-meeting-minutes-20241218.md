# Meeting Minutes 2024-12-18

(17:03) &lt;copierrj&gt;hi  
(17:03) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/yox-sdbx-eke  
(17:06) &lt;tfr42&gt;Welcome to the last TMC in year 2024  
(17:06) &lt;tfr42&gt;Chat log from last TMC meeting  
(17:06) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20241204  
(17:06) &lt;tfr42&gt;Any open tasks we can talk about?  
(17:08) &lt;tfr42&gt;Current status of the release pipeline "testdrive" project  
(17:08) &lt;tfr42&gt;Any other topics for today?  
(17:08) &lt;copierrj&gt;OGC API for Tiles  
(17:09) &lt;StephanR&gt;Pull Requests  
(17:09) &lt;tfr42&gt;Short review of the FOSS4G conference and the deegree talk  
(17:10) &lt;tfr42&gt;Ok, then let's start with FOSS4G  
(17:13) - dstenger joined  
(17:13) &lt;dstenger&gt;Hi  
(17:13) &lt;StephanR&gt;Hi  
(17:13) &lt;StephanR&gt;https://meet.google.com/yox-sdbx-eke  
(17:14) &lt;tfr42&gt;The talk about deegree was attended by approx. 20 people. Most of the people didn't know deegree.   
(17:15) &lt;copierrj&gt;https://www.osgeo.org/projects/deegree/  
(17:16) &lt;tfr42&gt;There was a quite interessting talk about the support of offical standards by the OSGeo community where deegree was mentioned  
(17:16) &lt;tfr42&gt;https://talks.osgeo.org/foss4g-2024-academic-track/talk/VQK7SK/  
(17:17) &lt;tfr42&gt;Slides are attached to the talk  
(17:17) &lt;tfr42&gt;It was announced that video recordings are going to be published soon.  
(17:18) &lt;tfr42&gt;Okay thanks to julianzz98  
(17:18) &lt;tfr42&gt;Well, than let's move to the next topic  
(17:19) &lt;tfr42&gt;OGC API Tiles and deegree support  
(17:20) &lt;tfr42&gt;A feature request is here https://github.com/deegree/deegree-ogcapi/issues/87  
(17:20) &lt;log-bot_&gt;deegree-ogcapi#87 Add support for OGC API Tiles Part 1 - Core Standard [feature,contributions welcome]  
(17:20) &lt;log-bot_&gt;deegree-ogcapi#87  tfr42 opened this issue on 2023-03-30 18:56 * updated 2023-03-30 18:59 * 0 comments  
(17:28) &lt;tfr42&gt;Translated post at Geonovum.nl: https://www-geonovum-nl.translate.goog/over-geonovum/actueel/ogc-api-standaarden-op-de-pas-toe-leg-uit-lijst?_x_tr_sl=nl&_x_tr_tl=en&_x_tr_hl=de&_x_tr_pto=wapp  
(17:30) &lt;tfr42&gt;Contribution and funding for this feature are welcome.  
(17:33) &lt;tfr42&gt;Next topic - releasing deegree and build infrastructure  
(17:34) &lt;tfr42&gt;There is a testdrive project at github to check the pipeline release step  
(17:34) &lt;tfr42&gt;https://github.com/deegree/testdrive  
(17:35) &lt;tfr42&gt;The corresponding Job is here: https://buildserver.deegree.org/view/misc/job/internal/job/testdrive  
(17:36) &lt;tfr42&gt;Last open task is to assign the right credentials to the maven process  
(17:36) &lt;tfr42&gt;This is still work in progress  
(17:38) &lt;StephanR&gt;https://buildserver.deegree.org/job/deegree-3.5/job/deegree-3.5-publish/12/console  
(17:38) &lt;StephanR&gt;using GIT_SSH to set credentials github.com/deegree/infrastructure deploy key infrastructure-READ-ONLY-2023-05-11  
(17:38) &lt;StephanR&gt;https://buildserver.deegree.org/view/misc/job/internal/job/testdrive/5/console  
(17:39) &lt;StephanR&gt;using GIT_ASKPASS to set credentials deegree-ci Personal Access Token  
(17:46) &lt;tfr42&gt;Next step is to get the release working  
(17:46) &lt;tfr42&gt;Proposals are welcome, please post PR to the repo  
(17:46) &lt;tfr42&gt;Then move on, last topic - Open PR  
(17:47) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1763  
(17:47) &lt;log-bot_&gt;deegree3#1763 Update documentation for minor release of deegree 3.6 [enhancement,TMC discussion,documentation]  
(17:47) &lt;log-bot_&gt;deegree3#1763  julianzz98 wants to merge 10 commits (85 files) from lat-lon:updateDeegreeDocu-1543  
(17:47) &lt;log-bot_&gt;deegree3#1763  build success at 2024-11-20 18:38 see https://buildserver.deegree.org/job/pull-request/job/PR-1763/2/display/redirect  
(17:55) &lt;dstenger&gt;+1  
(17:55) &lt;copierrj&gt;+1  
(17:56) &lt;StephanR&gt;+1  
(17:58) &lt;tfr42&gt;+1  
(17:58) &lt;copierrj&gt;merged  
(17:59) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1767  
(17:59) &lt;log-bot_&gt;deegree3#1767 Upgrade commons-io, commons-codec, h2, gson, log4j.version (3.6) [dependencies]  
(17:59) &lt;log-bot_&gt;deegree3#1767  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/dependencies-3136  
(17:59) &lt;log-bot_&gt;deegree3#1767  build success at 2024-12-14 21:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1767/1/display/redirect  
(17:59) &lt;copierrj&gt;+1  
(17:59) &lt;StephanR&gt;+1  
(17:59) &lt;dstenger&gt;+1  
(17:59) &lt;tfr42&gt;+1  
(17:59) &lt;copierrj&gt;merged  
(18:00) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1765  
(18:00) &lt;log-bot_&gt;deegree3#1765 Improvements for writing GeoJson for GML with nested geometries [enhancement,WMS]  
(18:00) &lt;log-bot_&gt;deegree3#1765  stempler wants to merge 2 commits (4 files) from stempler:fix/govserv-geojson  
(18:00) &lt;log-bot_&gt;deegree3#1765  build success at 2024-12-09 12:08 see https://buildserver.deegree.org/job/pull-request/job/PR-1765/1/display/redirect  
(18:18) &lt;tfr42&gt;Here my comment:  
(18:18) &lt;tfr42&gt;Can you please explain why do you see the need to throw an exception here? Does throwing the exception stops the generation of the GFI GeoJSON output.  
(18:20) &lt;tfr42&gt;Can you please explain why do you see the need to throw an exception here or is it intended to prevent misuse of the API here? Does throwing the exception stops the generation of the GFI GeoJSON output?   
(18:25) &lt;tfr42&gt;We intend to create a release on main (3.6) and the main-3.5 (3.5) branch. For releasing it would require a commit to the upstream repo and a merge. Are you OK that this could be done inbetween the TMC meetings. What we need is at least one review and approve  
(18:25) &lt;copierrj&gt;+1  
(18:25) &lt;StephanR&gt;+1  
(18:25) &lt;tfr42&gt;+1  
(18:25) &lt;julianzz98&gt;+1  
(18:25) &lt;dstenger&gt;+1  
(18:26) &lt;tfr42&gt;Cool, then let's see if we get it done ...  
(18:26) &lt;tfr42&gt;Next TMC meeting in 2025  
(18:26) &lt;tfr42&gt;Any proposals?  
(18:26) &lt;copierrj&gt;8th of januari?  
(18:27) &lt;tfr42&gt;+1  
(18:27) &lt;julianzz98&gt;+0  
(18:27) &lt;StephanR&gt;+0/1  
(18:27) &lt;dstenger&gt;+1  
(18:27) &lt;copierrj&gt;+1  
(18:27) &lt;tfr42&gt;Ok, thanks  
(18:28) &lt;tfr42&gt;Have nice holidays   
(18:28) &lt;julianzz98&gt;see you!  
(18:28) &lt;tfr42&gt;See you soon  
(18:28) &lt;tfr42&gt;bye  
(18:28) &lt;copierrj&gt;bye  
(18:28) &lt;StephanR&gt;Bye  
(18:28) &lt;dstenger&gt;Bye  
