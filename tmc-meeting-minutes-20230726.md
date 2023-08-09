# Meeting Minutes 2023-07-26

(17:00) &lt;StephanR&gt;Hi  
(17:00) &lt;tfr&gt;Hi  
(17:01) &lt;julianzz[m]&gt;hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/qgv-djuf-bwp  
(17:05) &lt;tfr&gt;Ok, what is on our agenda for today?  
(17:05) &lt;StephanR&gt;Chatlog from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230712  
(17:05) &lt;tfr&gt;Any open actions from last meeting?  
(17:07) &lt;tfr&gt;- Release 3.5.0 - last open task  
(17:07) &lt;stenger&gt;Release 3.4.34  
(17:07) &lt;tfr&gt;- anouncement to the community  
(17:08) &lt;tfr&gt;- changes infrastructure / Open PR  
(17:08) &lt;tfr&gt;- preparing bugfix release 3.5.1  
(17:09) &lt;tfr&gt;Anything else?  
(17:09) &lt;stenger&gt;open issues/PRs  
(17:09) &lt;tfr&gt;OK, then let's start  
(17:09) &lt;tfr&gt;Release 3.5.0  
(17:12) - log-bot joined  
(17:13) &lt;tfr&gt;the Release has been built and published on July 12  
(17:13) &lt;tfr&gt;Open tasks are listed in https://github.com/deegree/deegree3/issues/1120#issuecomment-1635664291  
(17:13) &lt;log-bot&gt;deegree3#1120 Preparing next release version (deegree web services 3.5) [TMC discussion,website,wiki]  
(17:13) &lt;log-bot&gt;deegree3#1120  tfr42 opened this issue on 2021-01-28 16:08 * updated 2023-07-25 07:55 * 6 comments  
(17:17) &lt;tfr&gt;The docker image is build by docker actions https://github.com/deegree/deegree3-docker/actions  
(17:18) &lt;tfr&gt;https://github.com/deegree/deegree3-docker/blob/main/.github/workflows/docker-image.yaml  
(17:23) - stenger quit (Quit: Client closed)  
(17:24) - stenger joined  
(17:25) &lt;tfr&gt;I do propose to drop the tagging in the deegree/deegree3-docker repository.  
(17:26) &lt;stenger&gt;+1  
(17:26) &lt;StephanR&gt;+1  
(17:28) &lt;tfr&gt;+1  
(17:30) &lt;tfr&gt;Ok good. I will update the releasing deegree wiki page  
(17:30) &lt;StephanR&gt;great  
(17:31) &lt;tfr&gt;Second optimization of the docker image build and release process  
(17:31) &lt;tfr&gt;I do propose to drop the release tag in the deegree/deegree3-docker/ repo  
(17:31) &lt;stenger&gt;+1  
(17:32) &lt;StephanR&gt;+1  
(17:33) &lt;tfr&gt;+1  
(17:35) &lt;tfr&gt;Ok, thanks. I will update the wiki page.  
(17:35) &lt;tfr&gt;Regarding the page https://www.deegree.org/download/ there are some minor changes  
(17:36) &lt;tfr&gt;Please review and agree/disagree.  
(17:38) &lt;stenger&gt;+1  
(17:38) &lt;StephanR&gt;+1  
(17:38) &lt;tfr&gt;+1  
(17:39) &lt;tfr&gt;Last check regarding the EOL as documented in https://github.com/deegree/deegree3/wiki/End-of-Life-and-Support-Matrix  
(17:40) &lt;julianzz[m]&gt;https://github.com/deegree/deegree3/issues/1551  
(17:40) &lt;log-bot&gt;deegree3#1551 Adjust example configuration for the service metadata [enhancement,easy]  
(17:40) &lt;log-bot&gt;deegree3#1551  julianzz98 opened this issue on 2023-07-26 15:34 * updated 2023-07-26 15:34 * 0 comments  
(17:40) &lt;julianzz[m]&gt;created a issue regarding the metadata example template  
(17:41) &lt;tfr&gt;I do propose to change the EOL for 3.4 to the 2023-10-26   
(17:41) &lt;stenger&gt;+1  
(17:42) &lt;StephanR&gt;+1  
(17:42) &lt;tfr&gt;+1  
(17:44) &lt;julianzz[m]&gt;+1  
(17:44) &lt;tfr&gt;Ok, wiki page is updated  
(17:45) &lt;tfr&gt;The email will be send out today.  
(17:46) &lt;tfr&gt;Next topic  
(17:46) &lt;tfr&gt;anouncement to the community  
(17:54) &lt;julianzz[m]&gt;An image template for the release will be provided   
(17:54) &lt;julianzz[m]&gt;which should accompany the official release messages on the social channels  
(17:54) &lt;stenger&gt;+1  
(17:54) &lt;tfr&gt;+1  
(17:54) &lt;StephanR&gt;+1  
(17:56) &lt;tfr&gt;Please add the image to the repo as described in https://github.com/deegree/deegree3/wiki/Marketing  
(17:58) &lt;tfr&gt;Next topic   
(17:59) &lt;tfr&gt;changes infrastructure / Open PR  
(17:59) - jzilz joined  
(17:59) &lt;jzilz&gt;+1  
(17:59) &lt;tfr&gt;Required upgrades of Nexus and Jenkins are provided as PR  
(18:00) &lt;tfr&gt;For Nexus upgrade to 3.57.1  
(18:00) &lt;tfr&gt;https://github.com/deegree/infrastructure/pull/78  
(18:02) &lt;stenger&gt;+1  
(18:03) &lt;StephanR&gt;+1  
(18:03) &lt;jzilz&gt;+1  
(18:03) &lt;tfr&gt;+1  
(18:03) &lt;StephanR&gt;merged  
(18:04) &lt;tfr&gt;Upgrade Jenkins to v2.401.2  
(18:04) &lt;tfr&gt;https://github.com/deegree/infrastructure/pull/79  
(18:04) &lt;tfr&gt;+1  
(18:04) &lt;jzilz&gt;+1  
(18:05) &lt;stenger&gt;+1  
(18:05) &lt;StephanR&gt;+1  
(18:05) &lt;StephanR&gt;merged  
(18:08) &lt;StephanR&gt;containers are updating on central  
(18:09) &lt;StephanR&gt;jenkins is up again  
(18:09) &lt;tfr&gt;cool  
(18:09) &lt;jzilz&gt;Issue for upgrading the deegree demos was created: https://github.com/deegree/deegree3/issues/1552  
(18:09) &lt;log-bot&gt;deegree3#1552 Upgrade deegree demos to deegree version 3.5 [website]  
(18:09) &lt;log-bot&gt;deegree3#1552  julianzz98 opened this issue on 2023-07-26 16:09 * updated 2023-07-26 16:09 * 0 comments  
(18:12) &lt;tfr&gt;Please note my changes  
(18:13) &lt;tfr&gt;in https://github.com/deegree/infrastructure/issues/77  
(18:13) &lt;jzilz&gt;+1  
(18:14) &lt;stenger&gt;+1  
(18:16) &lt;tfr&gt;The jenkins plugins have been updated  
(18:16) &lt;tfr&gt;The server is re-starting....  
(18:16) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/1548  
(18:16) &lt;log-bot&gt;deegree3#1548 WFS 1.1.0 GetFeature Request fails with BLOB Mode  [bug,WFS]  
(18:16) &lt;log-bot&gt;deegree3#1548  lgoltz opened this issue on 2023-07-24 19:59 * updated 2023-07-26 11:20 * 0 comments  
(18:21) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1550  
(18:21) &lt;log-bot&gt;deegree3#1550 Use targed gml namespace if boundedBy/geometry is in gml namespace [bug,WFS]  
(18:21) &lt;log-bot&gt;deegree3#1550  dstenger wants to merge 1 commits (2 files) from lat-lon:fixUnboundGmlNamespace-1548  
(18:21) &lt;log-bot&gt;deegree3#1550  build error at 2023-07-26 13:19 see https://buildserver.deegree.org/job/pull-request/job/PR-1550/1/display/redirect  
(18:23) &lt;tfr&gt;The CI build failed. The reason is the issue #77 we just talked about.  
(18:24) &lt;tfr&gt;To get the job back to green. The password for the nexus user needs an update. I will take action.  
(18:24) &lt;tfr&gt;I do propose to put the PR #1550 on milestone 3.5.1  
(18:34) &lt;tfr&gt;+1  
(18:34) &lt;StephanR&gt;+1  
(18:34) &lt;stenger&gt;+1  
(18:34) &lt;jzilz&gt;+1  
(18:35) &lt;tfr&gt;What about to prepare a back-port for 3.4?  
(18:42) &lt;tfr&gt;0  
(18:42) &lt;stenger&gt;-1  
(18:43) &lt;StephanR&gt;0 (up until there is demand for that)  
(18:44) &lt;jzilz&gt;-1  
(18:48) &lt;tfr&gt;Next meeting 2023-08-09  
(18:49) &lt;StephanR&gt;+1  
(18:49) &lt;stenger&gt;+1  
(18:49) &lt;jzilz&gt;+1  
(18:49) &lt;tfr&gt;Ok, thanks! Talk to you soon!  
(18:50) &lt;StephanR&gt;Talk to you in two weeks  
(18:51) &lt;stenger&gt;Bye  
