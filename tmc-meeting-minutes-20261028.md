
# TMC Meeting Minutes 2026-10-28

(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;dstenger&gt;hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/meet/odd-xzcz-uae  
(17:11) &lt;dstenger&gt;Are there any leftovers from last meeting? https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20261014  
(17:12) &lt;dstenger&gt;I do not see any leftovers  
(17:12) &lt;dstenger&gt;Let's collect topics for today  
(17:12) &lt;StephanR&gt;Me neither  
(17:12) &lt;dstenger&gt;- deegree code sprint  
(17:13) &lt;StephanR&gt;- pending reports  
(17:13) &lt;StephanR&gt;- deegree3 PR  
(17:13) &lt;dstenger&gt;- deegree ogcapi PRs  
(17:14) &lt;dstenger&gt;Let's start with pending reports  
(17:15) &lt;StephanR&gt;Lets continue with GHSA-3rr8-fqm7-63hf  
(17:22) - tfr42 quit (Ping timeout: 245 seconds)  
(17:23) &lt;StephanR&gt;Patch looks fine, we agree to vote later in the meeting  
(17:25) &lt;dstenger&gt;Let's continue with GHSA-w4rr-mxvx-vrvh  
(17:28) - tfr42 joined  
(17:33) - tfr42 quit (Ping timeout: 258 seconds)  
(18:02) &lt;dstenger&gt;We created a patch incresing security but disabled existing functionality. We agree to vote later in the meeting.  
(18:13) &lt;dstenger&gt;Let's continue with code sprint  
(18:14) &lt;dstenger&gt;All of us agree with the proposal to start at UPH on Wednesday at 10:00 and end on Friday at 14:00  
(18:15) &lt;StephanR&gt;+1 I am totally fine with this solution, thanks to trf42 for organizing the location.  
(18:16) &lt;dstenger&gt;+1  
(18:16) &lt;julianzz98&gt;+1  
(18:17) &lt;dstenger&gt;Let's continue with voting  
(18:18) &lt;dstenger&gt;GHSA-3rr8-fqm7-63hf  
(18:18) &lt;dstenger&gt;+1  
(18:19) &lt;StephanR&gt;+1 (advisory-fix-2)  
(18:21) &lt;dstenger&gt;+1 (advisory-fix-2)  
(18:21) &lt;julianzz98&gt;+1 (advisory-fix-2)  
(18:22) &lt;StephanR&gt;Was documented in report  
(18:28) - copierrj joined  
(18:28) &lt;copierrj&gt;hi  
(18:28) &lt;StephanR&gt;Hi  
(18:28) &lt;StephanR&gt;https://meet.google.com/meet/odd-xzcz-uae?hl=de  
(18:30) &lt;StephanR&gt;Vote for GHSA-3rr8-fqm7-63hf (advisory-fix-2)  
(18:32) &lt;copierrj&gt;+1  
(18:32) &lt;StephanR&gt;+1  
(18:33) &lt;julianzz98&gt;+1  
(18:37) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/2008  
(18:37) &lt;log-bot&gt;deegree3#2008 Enhanced text decoration implementation and documentation for strikethrough and underline [enhancement,WMS]  
(18:37) &lt;log-bot&gt;deegree3#2008  stephanr wants to merge 1 commits (5 files) from gritGmbH:enhancement/clarify-text-decoration-options  
(18:37) &lt;log-bot&gt;deegree3#2008  build success at 2026-10-28 11:08 see https://buildserver.deegree.org/job/pull-request/job/PR-2008/1/display/redirect  
(18:37) &lt;julianzz98&gt;+1  
(18:37) &lt;StephanR&gt;+1  
(18:38) &lt;dstenger&gt;+1  
(18:38) &lt;copierrj&gt;+1  
(18:39) &lt;copierrj&gt;merged  
(18:39) &lt;julianzz98&gt;https://github.com/deegree/deegree-ogcapi/pull/227  
(18:39) &lt;log-bot&gt;deegree-ogcapi#227 Removed comments with localhost URLs from JSON response   
(18:39) &lt;log-bot&gt;deegree-ogcapi#227  lgoltz wants to merge 1 commits (3 files) from lat-lon:fix/removeComments-1890  
(18:39) &lt;log-bot&gt;deegree-ogcapi#227  build success at 2026-10-28 08:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-227/2/display/redirect  
(18:40) &lt;StephanR&gt;+1  
(18:40) &lt;copierrj&gt;+1  
(18:40) &lt;julianzz98&gt;+1  
(18:40) &lt;dstenger&gt;+1  
(18:40) &lt;copierrj&gt;merged  
(18:40) &lt;julianzz98&gt;https://github.com/deegree/deegree-ogcapi/pull/225  
(18:40) &lt;log-bot&gt;deegree-ogcapi#225 Implement formatting of GML responses [enhancement]  
(18:40) &lt;log-bot&gt;deegree-ogcapi#225  julianzz98 wants to merge 1 commits (1 files) from lat-lon:fix/gmlResponseFormatting-1857  
(18:40) &lt;log-bot&gt;deegree-ogcapi#225  build success at 2026-10-27 16:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-225/2/display/redirect  
(18:48) &lt;julianzz98&gt;I will review the usage of the IndentingXMLStreamWriter in deegree webservices and report again in the issue  
(18:48) - copierrj32 joined  
(18:49) - copierrj quit (Ping timeout: 240 seconds)  
(18:49) &lt;julianzz98&gt;I would propose that we create a release for deegree webservices and deegree ogcapi  
(18:49) &lt;copierrj32&gt;+1  
(18:49) &lt;StephanR&gt;+  
(18:50) &lt;StephanR&gt;+1  
(18:50) &lt;copierrj32&gt;next meeting 11th of november?  
(18:50) &lt;copierrj32&gt;18th?  
(18:50) &lt;StephanR&gt;+1 (both would be fine for me)  
(18:51) &lt;copierrj32&gt;+1  
(18:51) &lt;julianzz98&gt;+1  
(18:51) &lt;julianzz98&gt;I will create a PR for the dependency upgrade of deegree webservices  in deegree ogcapi  
(18:51) &lt;copierrj32&gt;let's settle for the 18th  
(18:51) &lt;dstenger&gt;+1 (18th)  
(18:51) &lt;copierrj32&gt;17:00h-18:00h  
(18:52) &lt;StephanR&gt;+1 (for the dependency upgrade of deegree-ogcapi)  
(18:52) &lt;copierrj32&gt;bye  
(18:52) &lt;StephanR&gt;+1 (for 18.11.2026 17:00-18:00)  
(18:52) &lt;dstenger&gt;Bye  