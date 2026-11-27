# TMC Meeting Minutes 2026-11-25 (CodeSprint at UPH in Essen - Day 1)

(10:01) &lt;tfr42&gt; Hello and good morning  
(10:02) &lt;tfr42&gt; Today we start the deegree community code sprint.  
(10:16) &lt;tfr42&gt; We will post here our agenda soon  
(10:17) &lt;tfr42&gt; You can read more about the code sprint in our github wiki  
(10:17) &lt;tfr42&gt; https://github.com/deegree/deegree3/wiki/CodeSprint_20261125_UPH  
(10:27) &lt;tfr42&gt; We are preparing our task list here https://github.com/orgs/deegree/projects/10  
(10:36) &lt;dstenger&gt; nmcli -f SSID,BSSID,FREQ,CHAN,SIGNAL dev wifi list  
(10:37) &lt;dstenger&gt; B2:9C:6C:70:63:67  
(15:30) &lt;tfr42&gt; We are still collecting the work items on the board.  
(16:48) &lt;tfr42&gt; Branch https://github.com/deegree/deegree3/tree/fix_1096_2 will be removed from repo  
(16:58) &lt;dstenger&gt; https://reposilite.com/  
(17:03) &lt;tfr42&gt; Upgrading Jenkins CI to recent version and running on JDK 25  
(17:03) &lt;tfr42&gt; https://github.com/deegree/infrastructure/pull/139  
(17:04) &lt;dstenger&gt; +1  
(17:05) &lt;tfr42&gt; +1  
(17:05) &lt;lyngo&gt; +1  
(17:06) &lt;StephanR&gt; +1  
(17:09) &lt;copierrj&gt; +1  
(17:12) &lt;copierrj&gt; merged  
(17:14) &lt;StephanR&gt; restarted some warnings occoured:  
(17:14) &lt;StephanR&gt; WARNING: Supplied DOM declares a default namespace, but is not created as namespace-aware  
(17:14) &lt;StephanR&gt; WARNING o.e.j.ee9.nested.ContextHandler#setContextPath: Empty contextPath  
(17:18) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2013  
(17:19) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2013  
(17:20) &lt;copierrj&gt; +1  
(17:20) &lt;lyngo&gt; +1  
(17:20) &lt;dstenger&gt; +1  
(17:20) &lt;tfr42&gt; +1  
(17:20) &lt;StephanR&gt; +1  
(17:21) &lt;copierrj&gt; merged  
(17:22) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2017  
(17:22) &lt;dstenger&gt; +1  
(17:22) &lt;tfr42&gt; +1  
(17:22) &lt;lyngo&gt; +1  
(17:22) &lt;StephanR&gt; +1  
(17:23) &lt;copierrj&gt; +1  
(17:23) &lt;copierrj&gt; merged  
(17:23) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2019  
(17:24) &lt;copierrj&gt; +1  
(17:24) &lt;tfr42&gt; +1  
(17:24) &lt;lyngo&gt; +1  
(17:24) &lt;dstenger&gt; +1  
(17:25) &lt;StephanR&gt; +1  
(17:25) &lt;copierrj&gt; merged  
(17:26) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2024  
(17:26) &lt;copierrj&gt; +1  
(17:26) &lt;tfr42&gt; +1  
(17:26) &lt;lyngo&gt; +1  
(17:26) &lt;StephanR&gt; +1  
(17:27) &lt;dstenger&gt; +1  
(17:27) &lt;copierrj&gt; merged  
(17:28) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2025  
(17:28) &lt;dstenger&gt; +1  
(17:28) &lt;copierrj&gt; +1  
(17:28) &lt;tfr42&gt; +1  
(17:28) &lt;lyngo&gt; +1  
(17:29) &lt;StephanR&gt; +1  
(17:29) &lt;copierrj&gt; merged  
(17:29) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2027  
(17:29) &lt;tfr42&gt; +1  
(17:30) &lt;lyngo&gt; +1  
(17:30) &lt;dstenger&gt; +1  
(17:30) &lt;copierrj&gt; +1  
(17:30) &lt;StephanR&gt; +1  
(17:30) &lt;copierrj&gt; merged  
(17:30) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2028  
(17:31) &lt;dstenger&gt; +1  
(17:31) &lt;tfr42&gt; +1  
(17:31) &lt;copierrj&gt; +1  
(17:31) &lt;StephanR&gt; +1  
(17:32) &lt;lyngo&gt; +1  
(17:32) &lt;copierrj&gt; merged  
(17:33) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2032  
(17:33) &lt;copierrj&gt; +1  
(17:33) &lt;lyngo&gt; +1  
(17:33) &lt;tfr42&gt; +1  
(17:33) &lt;dstenger&gt; +1  
(17:34) &lt;julianzz98&gt; +1  
(17:34) &lt;StephanR&gt; +1  
(17:35) &lt;copierrj&gt; merged  
(17:35) &lt;julianzz98&gt; No one told me you were in this chat  
(17:35) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2033  
(17:56) &lt;StephanR&gt; +1  
(17:56) &lt;copierrj&gt; +1  
(17:56) &lt;dstenger&gt; +1  
(17:56) &lt;tfr42&gt; +1  
(17:56) &lt;julianzz98&gt; +1  
(17:57) &lt;lyngo&gt; +1  
(17:57) &lt;copierrj&gt; merged  
(18:06) &lt;lyngo&gt; https://github.com/deegree/deegree.github.io/pull/19  
(18:09) &lt;dstenger&gt; +1  
(18:09) &lt;julianzz98&gt; +1  
(18:10) &lt;tfr42&gt; +1  
(18:10) &lt;copierrj&gt; +1  
(18:12) &lt;lyngo&gt; +1  
(18:12) &lt;StephanR&gt; +1  
(18:12) &lt;copierrj&gt; merged  
(18:51) &lt;julianzz98&gt; I will be out then. Have a nice evening and see you tomorrow!  
