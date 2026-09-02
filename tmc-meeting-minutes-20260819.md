# TMC Meeting Minutes 2026-08-19

(15:00) &lt;dstenger&gt; Hi  
(15:01) &lt;julianzz98&gt; hi  
(15:02) &lt;tfr42&gt; Hi  
(15:04) &lt;dstenger&gt; https://meet.google.com/muv-oqnu-rsi  
(15:08) &lt;dstenger&gt; Are there any leftovers from last meeting? https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260805  
(15:10) &lt;dstenger&gt; Releases were created  
(15:10) &lt;dstenger&gt; Otherwise I do not see any leftovers  
(15:10) &lt;tfr42&gt; What about issue https://github.com/deegree/deegree3/issues/1974  
(15:10) &lt;log-bot&gt; deegree3#1974 Possible bug when calculating the size of external legend graphics [WMS]  
(15:10) &lt;log-bot&gt; deegree3#1974  MathiasLuecker opened this issue on 2026-08-05 14:20 * updated 2026-08-10 14:10 * 3 comments  
(15:12) &lt;tfr42&gt; Topics for today:  
(15:12) &lt;tfr42&gt; - Infrastructure - Jenkins update  
(15:12) &lt;tfr42&gt; - PR approves  
(15:13) &lt;tfr42&gt; - Review https://github.com/deegree/deegree3/security/advisories  
(15:14) &lt;copierrj&gt; hi  
(15:14) &lt;dstenger&gt; https://meet.google.com/muv-oqnu-rsi  
(15:14) &lt;dstenger&gt; Hi  
(15:17) &lt;dstenger&gt; Let's start with https://github.com/deegree/deegree3/issues/1974  
(15:24) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/1912/changes  
(15:24) &lt;log-bot&gt; deegree3#1912 CLOSED NOT-MERGEABLE Fixed requesting of legend graphics each time the capabilities are requested [WMS]  
(15:24) &lt;log-bot&gt; deegree3#1912  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/legendSize-1105  
(15:24) &lt;log-bot&gt; deegree3#1912  build success at 2025-12-15 06:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1912/1/display/redirect  
(15:24) &lt;copierrj&gt; https://github.com/deegree/deegree3/pull/1912/changes#diff-89f03edf8ff1f64889f93548ddc3fbc763c57d3f5f9426b9f178decbfc578f72R107-R135  
(15:30) &lt;dstenger&gt; I can do further debugging and report back in the issue.  
(15:30) &lt;copierrj&gt; cool!  
(15:31) &lt;dstenger&gt; Let's continue with "Infrastructure - Jenkins update"  
(15:32) &lt;dstenger&gt; https://github.com/deegree/infrastructure/pull/133  
(15:36) &lt;copierrj&gt; +1  
(15:36) &lt;tfr42&gt; +1  
(15:36) &lt;julianzz98&gt; +1  
(15:36) &lt;dstenger&gt; +1  
(15:36) &lt;copierrj&gt; merged  
(15:37) &lt;copierrj&gt; https://www.jenkins.io/blog/2026/04/06/plugin-of-the-month/  
(15:38) &lt;copierrj&gt; they implemented to most important Blue Ocean feature to the regular UI  
(16:06) &lt;tfr42&gt; So, how do we proceed with the blue oceans plugins?  
(16:06) &lt;copierrj&gt; removed the zapper plugin  
(16:06) &lt;tfr42&gt; Shall we de-install them too?  
(16:08) &lt;copierrj&gt; somebody creating a new meet?  
(16:08) &lt;julianzz98&gt; or postpone it, didn t some of you wanted to leave on time?  
(16:09) &lt;dstenger&gt; https://meet.google.com/iwv-qbpf-cdd  
(16:09) &lt;tfr42&gt; let's finish to open topics  
(16:09) &lt;tfr42&gt; and find a new meeting date  
(16:10) &lt;copierrj&gt; https://plugins.jenkins.io/pipeline-graph-view/  
(16:20) &lt;tfr42&gt; Currenlty the blue ocean plugin is linked in the PR view. So some research needs to be done how to change this and configure it to the classic view  
(16:20) &lt;tfr42&gt; I will open an issue for this  
(16:21) &lt;tfr42&gt; Next meeting?  
(16:21) &lt;tfr42&gt; in 2 weeks?  
(16:22) &lt;dstenger&gt; 0  
(16:22) &lt;julianzz98&gt; +1  
(16:22) &lt;copierrj&gt; 2nd of september 17:00CET  
(16:22) &lt;julianzz98&gt; +1  
(16:22) &lt;dstenger&gt; 0  
(16:22) &lt;tfr42&gt; +1  
(16:23) &lt;copierrj&gt; bye  
(16:23) &lt;julianzz98&gt; bye  
(16:23) &lt;dstenger&gt; Bye  

*NOTE:* Timestamps are in UTC and not in local time.