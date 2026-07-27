# TMC Meeting Minutes 2026-07-22

(16:58) &lt;dstenger&gt;Hi  
(16:59) &lt;StephanR&gt;Hi  
(17:00) - julianzz98 joined  
(17:00) &lt;StephanR&gt;https://meet.google.com/noc-qjgw-gff  
(17:00) &lt;julianzz98&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:06) - julianzz98 quit (Ping timeout: 245 seconds)  
(17:06) - julianzz98 joined  
(17:06) - copierrj joined  
(17:07) &lt;copierrj&gt;hi  
(17:07) &lt;StephanR&gt;Hi  
(17:07) &lt;StephanR&gt;https://meet.google.com/noc-qjgw-gff  
(17:12) &lt;tfr42&gt;Welcome to our TMC meeting  
(17:12) &lt;tfr42&gt;Any open tasks from last meeting?  
(17:12) &lt;StephanR&gt;Chat log of the last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260708  
(17:13) &lt;StephanR&gt;- (From last meeting) Infrastructure  
(17:13) &lt;dstenger&gt;The only leftover was to fix the demo  
(17:14) &lt;dstenger&gt;Topics for this meeting:  
(17:14) &lt;copierrj&gt;SLD/SLD_BODY GetMap/GetFeatureInfo parameter  
(17:15) &lt;dstenger&gt;- short recap of FOSS4G Europe  
(17:15) &lt;tfr42&gt;And the other reported security advisories  
(17:16) &lt;dstenger&gt;Finally, there are PRs to be merged  
(17:16) &lt;tfr42&gt;Ok  
(17:17) &lt;StephanR&gt;So regarding infrastructure https://github.com/deegree/infrastructure/pull/132  
(17:22) &lt;dstenger&gt;Great, thank you  
(17:24) &lt;dstenger&gt;Let's continue with recap of FOSS4G Europe  
(17:25) &lt;dstenger&gt;Link to the slides of the talk about deegree: https://talks.osgeo.org/media/foss4g-europe-2026/submissions/CSQXBH/resources/FOSS4G_Europe_2026_deegree_D_voLIEe9.pdf  
(17:25) &lt;dstenger&gt;Link to the abstract: https://talks.osgeo.org/foss4g-europe-2026/talk/CSQXBH/  
(17:25) &lt;julianzz98&gt;Thanks!  
(17:26) &lt;tfr42&gt;Critical reported security advisories at GitHub  
(17:29) &lt;tfr42&gt;The first one is https://github.com/deegree/deegree3/security/advisories/GHSA-6f8q-rv7c-9cww  
(17:42) - dstenger quit (Quit: Client closed)  
(17:42) - dstenger joined  
(17:48) &lt;tfr42&gt;Please vote for it either PR   
(17:48) &lt;tfr42&gt; advisory-fix-1  
(17:48) &lt;tfr42&gt;or  
(17:48) &lt;tfr42&gt;  advisory-fix-2  
(17:49) &lt;copierrj&gt;+1 for advisory-fix-1  
(17:52) &lt;dstenger&gt;+1 for advisory-fix-1  
(17:52) &lt;julianzz98&gt;+1 for advisory-fix-1  
(17:56) - julianzz98 quit (Quit: Client closed)  
(17:56) - copierrj quit (Quit: Client closed)  
(17:57) - copierrj joined  
(17:58) &lt;StephanR&gt;+1 for advisory-fix-1 with trim()  
(18:00) &lt;StephanR&gt;example from spring boot https://github.com/advisories/GHSA-8hfc-fq58-r658  
(18:01) &lt;copierrj&gt;https://docs.github.com/en/code-security/tutorials/fix-reported-vulnerabilities/write-security-advisories#examples  
(18:01) &lt;StephanR&gt;example: &gt;= 3.4.0, &lt;= 3.4.13  
(18:01) - tfr43 joined  
(18:17) - julianzz98 joined  
(18:18) &lt;tfr42&gt;https://github.com/deegree/deegree3-ghsa-r8fp-9pvf-5q6f/pull/1  
(18:18) &lt;copierrj&gt;+1  
(18:18) &lt;StephanR&gt;+1  
(18:18) &lt;tfr42&gt;+1  
(18:18) &lt;julianzz98&gt;+1  
(18:20) &lt;tfr42&gt;merged  
(18:20) - dstenger quit (Quit: Client closed)  
(18:20) - dstenger joined  
(18:22) &lt;tfr42&gt;Short discussion on https://github.com/geoserver/geoserver/security/advisories/GHSA-cqpc-x2c6-2gmf  
(18:32) - dstenger quit (Ping timeout: 245 seconds)  
(18:39) &lt;tfr42&gt;We need to prepare releases for deegree webservices and ogcapi.  
(18:39) &lt;tfr42&gt;3.6.10 for webservices  
(18:40) &lt;tfr42&gt;2.0.6 for ogcapi  
(18:40) &lt;StephanR&gt;+1  
(18:40) &lt;tfr42&gt;+1  
(18:40) &lt;julianzz98&gt;+1  
(18:41) &lt;copierrj&gt;+1  
(18:43) &lt;tfr42&gt;Next meeting in two weeks  
(18:45) &lt;tfr42&gt;Wednesday 5th August 17:00 CEST  
(18:45) &lt;copierrj&gt;+1  
(18:46) &lt;tfr42&gt;+1  
(18:46) &lt;StephanR&gt;+1  
(18:46) &lt;julianzz98&gt;+1  
(18:46) &lt;copierrj&gt;bye  
