# TMC Meeting Minutes 2026-02-25

(17:00) &lt;julianzz98&gt;hi  
(17:01) - dstenger joined  
(17:01) &lt;dstenger&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/mfj-kevb-cws  
(17:06) - copierrj joined  
(17:06) &lt;copierrj&gt;hi  
(17:06) &lt;StephanR&gt;Hi  
(17:07) &lt;StephanR&gt;https://meet.google.com/mfj-kevb-cws  
(17:08) &lt;copierrj&gt;Let's collect topics?  
(17:09) &lt;copierrj&gt;No leftovers from last meeting, right?  
(17:09) &lt;dstenger&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260211  
(17:09) &lt;StephanR&gt;- pr for sbom diff on the deegree/deegree3 pipeline  
(17:10) &lt;julianzz98&gt;Nope - but we created a new deegree ogcapi 2.0.3 release, all tests were successful  
(17:10) &lt;copierrj&gt;https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-2.0.3  
(17:10) &lt;StephanR&gt;- pr for deegree/deegree-ogcapi webapp variants  
(17:10) &lt;StephanR&gt;- pr for deegree/deegree3 webapp variants  
(17:10) &lt;julianzz98&gt;- pr for website changes  
(17:10) &lt;julianzz98&gt;-pr for documentation deegree ogcapi  
(17:11) &lt;julianzz98&gt;https://github.com/deegree/deegree.github.io/pull/11  
(17:11) &lt;log-bot&gt;deegree.github.io#11 Publish deegree ogcapi 2.0.3 bugfix version  
(17:11) &lt;log-bot&gt;deegree.github.io#11  julianzz98 wants to merge 1 commits (2 files) from julianzz98:prepareBugfix203-1258  
(17:12) &lt;copierrj&gt;+1  
(17:13) &lt;StephanR&gt;+1  
(17:13) &lt;dstenger&gt;+1  
(17:13) &lt;julianzz98&gt;+1  
(17:13) &lt;copierrj&gt;merged  
(17:14) &lt;julianzz98&gt;Another one for deegree ogcapi:  
(17:14) &lt;julianzz98&gt;https://github.com/deegree/deegree-ogcapi/pull/193  
(17:14) &lt;log-bot&gt;deegree-ogcapi#193 Updated deegree ogcapi documentation to include MS SQL Server compatibility [documentation]  
(17:14) &lt;log-bot&gt;deegree-ogcapi#193  julianzz98 wants to merge 1 commits (6 files) from lat-lon:updateDocumentation-1259  
(17:14) &lt;log-bot&gt;deegree-ogcapi#193  build success at 2026-02-22 01:20 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-193/1/display/redirect  
(17:16) &lt;StephanR&gt;+1  
(17:16) &lt;copierrj&gt;+1  
(17:17) &lt;dstenger&gt;+1  
(17:17) &lt;julianzz98&gt;+1  
(17:17) &lt;copierrj&gt;merged  
(17:17) &lt;StephanR&gt;https://github.com/deegree/deegree-ogcapi/pull/194  
(17:17) &lt;log-bot&gt;deegree-ogcapi#194 Align webapp variants with and without jndi driver [enhancement]  
(17:17) &lt;log-bot&gt;deegree-ogcapi#194  stephanr wants to merge 2 commits (4 files) from gritGmbH:enhancement/webapp-variants  
(17:17) &lt;log-bot&gt;deegree-ogcapi#194  build success at 2026-02-25 14:28 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-194/2/display/redirect  
(17:31) &lt;StephanR&gt;So i would suggest to postpone this pr for the next meeting to do the final decision, so please add your thoughts to the pr  
(17:33) &lt;StephanR&gt;And as well we should postpne the deegree3 one as well https://github.com/deegree/deegree3/pull/1938  
(17:33) &lt;log-bot&gt;deegree3#1938 Align webapp variants with and without jndi driver [TMC discussion]  
(17:33) &lt;log-bot&gt;deegree3#1938  stephanr wants to merge 2 commits (15 files) from gritGmbH:enhancement/slim-webapp-nodriver  
(17:33) &lt;log-bot&gt;deegree3#1938  build success at 2026-02-25 14:36 see https://buildserver.deegree.org/job/pull-request/job/PR-1938/1/display/redirect  
(17:42) &lt;dstenger&gt;I am in favor of the change. Let's do the final vote in the next meeting.  
(17:42) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1935  
(17:42) &lt;log-bot&gt;deegree3#1935 Upgraded maven dependencies to latest versions  
(17:42) &lt;log-bot&gt;deegree3#1935  lgoltz wants to merge 1 commits (3 files) from lat-lon:fix/upgradeDependencies-3.6  
(17:42) &lt;log-bot&gt;deegree3#1935  build success at 2026-02-18 08:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1935/1/display/redirect  
(17:44) &lt;dstenger&gt;+1  
(17:44) &lt;copierrj&gt;+1  
(17:44) &lt;julianzz98&gt;+1  
(17:44) &lt;StephanR&gt;+1  
(17:44) &lt;copierrj&gt;merged  
(17:45) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1937  
(17:45) &lt;log-bot&gt;deegree3#1937 NOT-MERGEABLE Enhance build pipeline with SBOM comparsion [ready,TMC discussion,dependencies,CI and build]  
(17:45) &lt;log-bot&gt;deegree3#1937  stephanr wants to merge 2 commits (1 files) from deegree:enhancement/sbom-comparsion  
(17:45) &lt;log-bot&gt;deegree3#1937  build success at 2026-02-25 12:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1937/1/display/redirect  
(17:54) &lt;copierrj&gt;+1  
(17:54) &lt;julianzz98&gt;+1  
(17:55) &lt;dstenger&gt;+1  
(17:55) &lt;StephanR&gt;+1  
(17:58) &lt;copierrj&gt;merged  
(18:02) &lt;copierrj&gt;next meeting?  
(18:02) &lt;copierrj&gt;11th of March 17:00h  
(18:02) &lt;StephanR&gt;+1  
(18:03) &lt;dstenger&gt;+1  
(18:03) &lt;copierrj&gt;+1  
(18:03) &lt;julianzz98&gt;+1  
(18:04) &lt;copierrj&gt;bye  
(18:04) &lt;julianzz98&gt;bye  
