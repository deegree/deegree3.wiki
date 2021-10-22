# TMC Meeting Minutes 2021-10-22

(11:02) &lt;tfr42&gt;hi  
(11:02) &lt;stenger&gt;Hi  
(11:03) - copierrj joined  
(11:03) &lt;tfr42&gt;hi  
(11:03) &lt;copierrj&gt;hi  
(11:04) &lt;StephanR&gt;Hi  
(11:04) &lt;StephanR&gt;https://meet.google.com/php-dtsh-xfx  
(11:04) &lt;tfr42&gt;Hello  
(11:04) &lt;tfr42&gt;what is on our agenda for today?  
(11:05) &lt;stenger&gt;Discussion about GmlTool  
(11:06) &lt;stenger&gt;Fixes download url using nexus 3 rest api, ​https://github.com/deegree/deegree3/pull/1168  
(11:06) &lt;stenger&gt;PRs for Fixes download url using nexus 3 rest api, ​https://github.com/deegree/deegree3/pull/1168  
(11:06) &lt;stenger&gt;Integrationstests: https://github.com/deegree/deegree3/pull/1215  
(11:07) &lt;tfr42&gt;Issue https://github.com/deegree/deegree3/issues/1208  
(11:07) &lt;stenger&gt;PRs for deegree-ogcapi: ​https://github.com/deegree/deegree-ogcapi/pulls  
(11:10) &lt;tfr42&gt;Ok, then let's start with the GmlTool  
(11:12) &lt;tfr42&gt;the GmlTool is an extended version of the https://github.com/deegree/deegree3/tree/master/deegree-tools/deegree-tools-config  
(11:12) &lt;tfr42&gt;and contains the functionality to import GML data from the command line  
(11:13) &lt;tfr42&gt;instead of importing data via the WFS-T interface  
(11:16) &lt;tfr42&gt;it is optimized to handle large GML files (&gt;1 GB)   
(11:17) &lt;tfr42&gt;it also uses the Spring Framework  
(11:18) &lt;tfr42&gt;the version of Spring used in the GmlTool is in conflict with the version used in the deegree-spring module https://github.com/deegree/deegree3/tree/master/deegree-spring   
(11:19) &lt;tfr42&gt;The proposal is to drop the module https://github.com/deegree/deegree3/tree/master/deegree-spring and to move it to https://github.com/deegree/deegree3/tree/master/uncoupled  
(11:23) &lt;tfr42&gt;Another option is to create a new repo for the GmlTool.  
(11:25) &lt;tfr42&gt;Then the module https://github.com/deegree/deegree3/tree/master/deegree-tools/deegree-tools-config can be removed.  
(11:28) &lt;tfr42&gt;The proposed steps to integrate it into the deegree project is to first push it to a public repo on github and to mark it as "incubation"  
(11:29) &lt;tfr42&gt;then the TMC decides which of the two options we are going to choose  
(11:36) &lt;stenger&gt;Proposal: Move all tools in https://github.com/deegree/deegree3/tree/master/deegree-tools/ to a new repository.  
(11:36) &lt;StephanR&gt;I would prefer to keep the infrastructure overhead as low as possible, but I can agree to both options.  
(11:39) &lt;tfr42&gt;The TMC has the notion to (re)move the deegree-spring module with the next major version  
(11:39) &lt;stenger&gt;+1  
(11:39) &lt;tfr42&gt;+1  
(11:39) &lt;copierrj&gt;+1  
(11:39) &lt;StephanR&gt;+1  
(11:40) &lt;StephanR&gt;Added a bullet point "Move the obsolete module deegree-spring to the uncoupled section" to the issue https://github.com/deegree/deegree3/issues/1120  
(11:43) &lt;tfr42&gt;Ok, then let's move on with the integration tests  
(11:43) &lt;stenger&gt;Integrationstests: https://github.com/deegree/deegree3/pull/1215  
(11:43) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1215  
(11:44) &lt;copierrj&gt;+1  
(11:45) &lt;StephanR&gt;realted issue: https://github.com/deegree/deegree3/issues/1209  
(11:46) &lt;StephanR&gt;i added the current immages to the issue https://github.com/deegree/deegree3/issues/1209#issuecomment-949462857  
(11:46) &lt;copierrj&gt;consideration: drop support for GIF   
(11:53) &lt;StephanR&gt;Last try to fix that integration test was https://github.com/deegree/deegree3/pull/1165  
(11:54) &lt;StephanR&gt;+1 (should be merged to get unstuck, but the error seems to be not format related)  
(11:55) &lt;stenger&gt;+1  
(11:55) &lt;tfr42&gt;+1  
(11:58) &lt;copierrj&gt;merged  
(12:01) &lt;stenger&gt;PRs for deegree-ogcapi: ​https://github.com/deegree/deegree-ogcapi/pulls  
(12:01) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/pull/3  
(12:02) &lt;stenger&gt;+1  
(12:02) &lt;copierrj&gt;+1  
(12:02) &lt;tfr42&gt;+1  
(12:03) &lt;StephanR&gt;+1  
(12:03) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/pull/2  
(12:04) &lt;tfr42&gt;+1  
(12:04) &lt;stenger&gt;+1  
(12:05) &lt;StephanR&gt;+1  
(12:05) &lt;copierrj&gt;+1  
(12:07) &lt;tfr42&gt;The list of merged PR after last release: https://github.com/deegree/deegree3/pulls?q=is%3Apr++is%3Amerged+merged%3A%3E2021-08-31+  
(12:08) &lt;tfr42&gt;Shall we publish a release version 3.4.18?  
(12:08) &lt;stenger&gt;+1  
(12:08) &lt;tfr42&gt;+1  
(12:08) &lt;copierrj&gt;+1  
(12:08) &lt;StephanR&gt;+1  
(12:09) &lt;tfr42&gt;OK, I will prepare the release version  
(12:09) &lt;copierrj&gt;thanks  
(12:09) &lt;tfr42&gt;Next meeting  
(12:15) &lt;tfr42&gt;Wednesday 3rd Nov 2021 at 18:00 CET  
(12:16) &lt;copierrj&gt;+1  
(12:16) &lt;StephanR&gt;+1  
(12:16) &lt;stenger&gt;+1  
(12:17) &lt;copierrj&gt;bye  
(12:17) - copierrj quit (Quit: Client closed)  
(12:17) &lt;stenger&gt;bye  
