# Meeting Minutes 2024-08-28

(17:00) &lt;julianzz98&gt;hi  
(17:00) - stenger joined  
(17:00) &lt;stenger&gt;Hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;tfr42&gt;Hi  
(17:03) &lt;StephanR&gt;https://meet.google.com/iod-xqhn-nnd  
(17:08) &lt;StephanR&gt;Meeting minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240814  
(17:09) &lt;tfr42&gt;Any open tasks from last meeting?  
(17:09) &lt;tfr42&gt;Release Build of deegree OGCAPI 1.3 completed  
(17:09) &lt;tfr42&gt;Publishing of XSD and documentation is still pending.   
(17:11) - copierrj joined  
(17:11) &lt;copierrj&gt;hi  
(17:11) &lt;StephanR&gt;Hi  
(17:11) &lt;StephanR&gt;https://meet.google.com/iod-xqhn-nnd  
(17:12) &lt;tfr42&gt;What are on our agenda for today?  
(17:13) &lt;stenger&gt;deegree-ogcapi PRs  
(17:13) &lt;copierrj&gt;other PRs  
(17:16) &lt;StephanR&gt;Meeting minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240814  
(17:17) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/pull/127  
(17:17) &lt;log-bot&gt;deegree-ogcapi#127 Fixed text.slice for non string values [bug]  
(17:17) &lt;log-bot&gt;deegree-ogcapi#127  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/nonStringValuesInHtml-9924-197  
(17:17) &lt;log-bot&gt;deegree-ogcapi#127  build success at 2024-08-16 14:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-127/2/display/redirect  
(17:18) &lt;copierrj&gt;+1  
(17:18) &lt;julianzz98&gt;+1  
(17:18) &lt;stenger&gt;+1  
(17:19) &lt;StephanR&gt;+1  
(17:20) &lt;StephanR&gt;merged  
(17:24) &lt;copierrj&gt;https://github.com/deegree/deegree-ogcapi/pull/114  
(17:24) &lt;log-bot&gt;deegree-ogcapi#114 Enhance documentation about server side caching of HTML view [documentation]  
(17:24) &lt;log-bot&gt;deegree-ogcapi#114  dstenger wants to merge 2 commits (1 files) from lat-lon:handbookCaching  
(17:24) &lt;log-bot&gt;deegree-ogcapi#114  build success at 2024-08-16 14:53 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-114/7/display/redirect  
(17:25) &lt;stenger&gt;+1  
(17:25) &lt;tfr42&gt;+1  
(17:26) &lt;copierrj&gt;+1  
(17:29) &lt;StephanR&gt;For reference deegree3 adds a header in OGCFrontController see https://github.com/deegree/deegree3/blob/7cd2a8bd7ea2306311c9fa6381182344726f9e34/deegree-services/deegree-services-commons/src/api/java/org/deegree/services/controller/OGCFrontController.java#L295  
(17:36) &lt;StephanR&gt;+1  
(17:37) &lt;julianzz98&gt;+1  
(17:39) &lt;StephanR&gt;merged  
(17:40) &lt;tfr42&gt;New issue created about the cache control: https://github.com/deegree/deegree-ogcapi/issues/130  
(17:40) &lt;log-bot&gt;deegree-ogcapi#130 Missing cache control on REST resources [bug]  
(17:40) &lt;log-bot&gt;deegree-ogcapi#130  tfr42 opened this issue on 2024-08-28 15:39 * updated 2024-08-28 15:39 * 0 comments  
(17:40) &lt;StephanR&gt;Cool, thanks  
(17:40) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/pull/120  
(17:40) &lt;log-bot&gt;deegree-ogcapi#120 build(deps-dev): bump org.xmlunit:xmlunit-core from 2.9.1 to 2.10.0 [dependencies]  
(17:40) &lt;log-bot&gt;deegree-ogcapi#120  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.xmlunit-xmlunit-core-2.10.0  
(17:40) &lt;stenger&gt;+1  
(17:40) &lt;tfr42&gt;+1  
(17:40) &lt;copierrj&gt;+1  
(17:40) &lt;StephanR&gt;+1  
(17:40) &lt;julianzz98&gt;+1  
(17:40) &lt;copierrj&gt;merged  
(17:43) &lt;tfr42&gt;I do propose to build a bug fix release 1.3.1 of deegree ogcapi.  
(17:43) &lt;stenger&gt;+1  
(17:43) &lt;copierrj&gt;+1  
(17:43) &lt;StephanR&gt;+1  
(17:43) &lt;julianzz98&gt;+1  
(17:43) &lt;tfr42&gt;Thanks. I'll start the release pipeline for deegree ogcapi  
(17:44) &lt;stenger&gt;Thanks!  
(17:44) &lt;stenger&gt;Let's continue with deegree3 pull requests.  
(17:44) &lt;tfr42&gt;Then let's continue with deegree  
(17:44) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1734/  
(17:44) &lt;log-bot&gt;deegree3#1734 Fix config template for MS SQL Server in the deegree web console  
(17:44) &lt;log-bot&gt;deegree3#1734  julianzz98 wants to merge 2 commits (2 files) from lat-lon:fix/mssqlConfig-1733  
(17:44) &lt;log-bot&gt;deegree3#1734  build success at 2024-08-26 15:01 see https://buildserver.deegree.org/job/pull-request/job/PR-1734/1/display/redirect  
(17:44) &lt;copierrj&gt;+1  
(17:45) &lt;StephanR&gt;+1  
(17:46) &lt;julianzz98&gt;+1  
(17:46) &lt;stenger&gt;+1  
(17:48) - jmckenna quit (Remote host closed the connection)  
(17:48) - jmckenna joined  
(17:49) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1735  
(17:49) &lt;log-bot&gt;deegree3#1735  Enhanced documentation with examples how to configure different connection pool provider  
(17:49) &lt;log-bot&gt;deegree3#1735  copierrj wants to merge 3 commits (2 files) from deegree:backport_1677  
(17:50) &lt;stenger&gt;+1  
(17:51) &lt;julianzz98&gt;+1  
(17:51) &lt;copierrj&gt;+1  
(17:51) &lt;tfr42&gt;+1  
(17:51) &lt;StephanR&gt;+1  
(17:51) &lt;StephanR&gt;So votes please for both PRs #1734, #1735:  
(17:51) &lt;StephanR&gt;+1  
(17:52) &lt;copierrj&gt;+1  
(17:52) &lt;julianzz98&gt;+1  
(17:52) &lt;stenger&gt;+1  
(17:52) &lt;tfr42&gt;+1  
(17:53) &lt;StephanR&gt;both merged  
(17:55) - jmckenna quit (Remote host closed the connection)  
(17:56) - jmckenna joined  
(17:58) &lt;julianzz98&gt;bye sorry, have to rush  
(17:58) &lt;tfr42&gt;Ok, then let's call it a day   
(17:58) &lt;tfr42&gt;When do we meet next time?  
(18:02) &lt;copierrj&gt;11th of September 17:00h  
(18:02) &lt;stenger&gt;0  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;tfr42&gt;+1  
(18:02) - julianzz98 quit (Ping timeout: 256 seconds)  
(18:03) &lt;StephanR&gt;0 (i will skip this one)  
(18:04) &lt;tfr42&gt;Thanks  
(18:04) &lt;tfr42&gt;and talk to you soon  
(18:04) &lt;tfr42&gt;bye  
(18:04) &lt;copierrj&gt;bye  
(18:04) &lt;StephanR&gt;bye  
(18:04) &lt;stenger&gt;Bye  
