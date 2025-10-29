# TMC Meeting Minutes 2025-10-29

(17:05) &lt;tfr77&gt;Hi  
(17:05) &lt;StephanR&gt;Hi  
(17:05) &lt;StephanR&gt;Voice Channel https://meet.google.com/oey-osde-sjh  
(17:06) - julianzz98 quit (Quit: Client closed)  
(17:06) - julianzz98 joined  
(17:07) &lt;julianzz98&gt;hi  
(17:09) &lt;julianzz98&gt;https://libera.chat/guides/registration  
(17:12) &lt;tfr77&gt;Hello and welcome to our TMC meeting  
(17:15) &lt;tfr77&gt;the chat log from last TMC meeting  
(17:15) &lt;tfr77&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20251008  
(17:15) &lt;tfr77&gt;and the chat logs from the deegree code sprint  
(17:15) &lt;tfr77&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20251015  
(17:15) &lt;tfr77&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20251016  
(17:15) &lt;tfr77&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20251017  
(17:17) &lt;tfr77&gt;What is on our agenda for today?  
(17:18) &lt;StephanR&gt;- Infrastructure Pull Request  
(17:18) &lt;StephanR&gt;- Code Sprint - Stale bot enablement  
(17:20) - copierrj joined  
(17:20) &lt;copierrj&gt;h  
(17:20) &lt;copierrj&gt;hi  
(17:20) &lt;StephanR&gt;Hi  
(17:21) &lt;StephanR&gt;Voice Channel https://meet.google.com/oey-osde-sjh  
(17:21) &lt;tfr77&gt;- Open Issues with user questions  
(17:24) &lt;tfr77&gt;Ok, then let's start...  
(17:25) &lt;tfr77&gt;https://github.com/deegree/deegree3/issues/1873  
(17:25) &lt;log-bot&gt;deegree3#1873 Allow forced hardcoded webservice URLs [question,contributions welcome,container]  
(17:25) &lt;log-bot&gt;deegree3#1873  jruhe-adesso opened this issue on 2025-10-06 07:16 * updated 2025-10-26 14:27 * 1 comments  
(17:27) - tfr42 quit (Ping timeout: 256 seconds)  
(17:40) &lt;StephanR&gt;Code search url: https://github.com/search?q=repo%3Adeegree%2Fdeegree3%20Tunable&type=code  
(17:41) &lt;StephanR&gt;And documentation: https://github.com/deegree/deegree3/blob/main/deegree-documentation/src/main/asciidoc/appendix.adoc  
(17:42) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/113  
(17:43) &lt;copierrj&gt;+1  
(17:43) &lt;StephanR&gt;+1  
(17:43) &lt;dstenger&gt;+1  
(17:43) &lt;julianzz98&gt;+1  
(17:43) &lt;copierrj&gt;merged  
(17:46) &lt;StephanR&gt;Changes applied and containers restarted  
(17:46) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1902  
(17:46) &lt;log-bot&gt;deegree3#1902 Enable stale bot to automatically mark stale pr and close them after further inactivity [enhancement,CI and build]  
(17:46) &lt;log-bot&gt;deegree3#1902  stephanr wants to merge 1 commits (1 files) from deegree:enhancement/enable-github-stale-bot  
(17:46) &lt;log-bot&gt;deegree3#1902  build success at 2025-10-28 10:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1902/1/display/redirect  
(17:46) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1874#issuecomment-3455103595  
(17:46) &lt;log-bot&gt;deegree3#1874 Introduce automated mechanism closing stuck pull requests [TMC discussion,CI and build]  
(17:46) &lt;log-bot&gt;deegree3#1874  dstenger opened this issue on 2025-10-08 16:31 * updated 2025-10-28 08:12 * 4 comments  
(17:47) - tfr42 joined  
(17:50) &lt;copierrj&gt;+1  
(17:50) &lt;dstenger&gt;+1  
(17:50) &lt;StephanR&gt;+1  
(17:51) &lt;tfr77&gt;+1  
(17:52) &lt;julianzz98&gt;+1  
(17:52) &lt;copierrj&gt;merged  
(17:53) &lt;StephanR&gt;I will try to run it directly  
(17:53) &lt;dstenger&gt;+1  
(17:53) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1900  
(17:53) &lt;log-bot&gt;deegree3#1900 Improved code quality by removing unnecessary boxing of wrapper types [core]  
(17:53) &lt;log-bot&gt;deegree3#1900  dstenger wants to merge 1 commits (24 files) from lat-lon:unnecessaryBoxing  
(17:53) &lt;log-bot&gt;deegree3#1900  build success at 2025-10-23 11:40 see https://buildserver.deegree.org/job/pull-request/job/PR-1900/2/display/redirect  
(17:54) &lt;julianzz98&gt;+1  
(17:55) &lt;copierrj&gt;+1  
(17:55) &lt;dstenger&gt;+1  
(17:55) &lt;StephanR&gt;+1  
(17:55) &lt;tfr77&gt;+1  
(17:55) &lt;copierrj&gt;merged  
(17:56) - copierrj quit (Quit: Client closed)  
(17:57) &lt;tfr77&gt;As a reminder please have a look on these 2 issues and the latest comments  
(17:57) &lt;tfr77&gt;https://github.com/deegree/deegree3/issues/1628  
(17:57) &lt;log-bot&gt;deegree3#1628 Migration of JAI to Eclipse ImageN [TMC discussion,contributions welcome,funding welcome,dependencies,core]  
(17:57) &lt;log-bot&gt;deegree3#1628  tfr42 opened this issue on 2024-01-11 09:28 * updated 2025-10-26 14:46 * 5 comments  
(17:57) &lt;tfr77&gt;https://github.com/deegree/deegree3/issues/1837  
(17:57) &lt;log-bot&gt;deegree3#1837 Change imageio-ext dependencies back to upstream project as soon as JAXB 4.0 API is supported [contributions welcome,funding welcome,dependencies,core]  
(17:57) &lt;log-bot&gt;deegree3#1837  tfr42 opened this issue on 2025-07-03 17:32 * updated 2025-10-29 16:48 * 1 comments  
(17:58) - copierrj joined  
(17:58) &lt;tfr77&gt;Let's continue with PR  
(17:59) - julianzz98 quit (Quit: Client closed)  
(17:59) &lt;tfr77&gt;https://github.com/deegree/deegree3/pull/1901  
(18:00) &lt;log-bot&gt;deegree3#1901 NOT-MERGEABLE Improved configuration of maven site plugins to support maven site and Jenkins reports [documentation,CI and build]  
(18:00) &lt;log-bot&gt;deegree3#1901  tfr42 wants to merge 3 commits (1 files) from lat-lon:fix/stagingDir-1804  
(18:00) &lt;log-bot&gt;deegree3#1901  build success at 2025-10-26 16:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1901/1/display/redirect  
(18:01) &lt;dstenger&gt;+1  
(18:01) - julianzz98 joined  
(18:10) &lt;StephanR&gt;https://maven.apache.org/plugins/maven-site-plugin/jar-mojo.html  
(18:13) &lt;tfr77&gt;let's postpone it  
(18:14) &lt;tfr77&gt;I will check if the https://maven.apache.org/plugins/maven-site-plugin/jar-mojo.html can do the work of attaching the site JAR to the build and pushes it to Nexus repo  
(18:14) &lt;dstenger&gt;+1  
(18:14) &lt;tfr77&gt;One PR for deegree ogcapi:  
(18:14) &lt;tfr77&gt;https://github.com/deegree/deegree-ogcapi/pull/179  
(18:14) &lt;log-bot&gt;deegree-ogcapi#179 Fix access of the internal documentation [bug,documentation]  
(18:14) &lt;log-bot&gt;deegree-ogcapi#179  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/helpDoc-117  
(18:14) &lt;log-bot&gt;deegree-ogcapi#179  build success at 2025-10-26 16:08 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-179/2/display/redirect  
(18:18) &lt;julianzz98&gt;+1  
(18:18) &lt;tfr77&gt;+1  
(18:18) &lt;dstenger&gt;+1  
(18:18) &lt;copierrj&gt;+1  
(18:20) &lt;StephanR&gt;+1  
(18:20) &lt;copierrj&gt;merged  
(18:23) &lt;dstenger&gt;https://github.com/deegree/deegree-ogcapi/pull/177  
(18:23) &lt;log-bot&gt;deegree-ogcapi#177 Migrated to Cql2FilterParser from deegree core API [enhancement]  
(18:23) &lt;log-bot&gt;deegree-ogcapi#177  lgoltz wants to merge 1 commits (18 files) from lat-lon:feature/migrateToDeegreeCql2Parser-176  
(18:23) &lt;log-bot&gt;deegree-ogcapi#177  build error at 2025-10-26 16:07 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-177/3/display/redirect  
(18:23) &lt;dstenger&gt;Is blocked by release of deegree webservices 3.6.2, so postponed  
(18:24) &lt;julianzz98&gt;I will test the current deegree webservices 3.6.2-SNAPSHOT, if there is no blocking issue, we can create the release  
(18:24) &lt;julianzz98&gt;+1  
(18:24) &lt;dstenger&gt;+1  
(18:24) &lt;tfr77&gt;+1  
(18:25) &lt;copierrj&gt;+1  
(18:25) &lt;StephanR&gt;+1  
(18:26) &lt;tfr77&gt;Shall we prepare a new bug fix version 3.6.2 of deegree webservices?  
(18:27) &lt;dstenger&gt;+1  
(18:27) &lt;copierrj&gt;+1  
(18:27) &lt;tfr77&gt;+1  
(18:27) &lt;julianzz98&gt;+1  
(18:27) &lt;StephanR&gt;+1  
(18:28) &lt;tfr77&gt;Let's conclude the meeting with  
(18:28) &lt;tfr77&gt;when to meet next?  
(18:28) &lt;tfr77&gt;In 2 weeks?  
(18:28) &lt;StephanR&gt;+1  
(18:28) &lt;julianzz98&gt;ok, see you then!  
(18:28) &lt;julianzz98&gt;+1  
(18:28) &lt;tfr77&gt;+1  
(18:29) &lt;dstenger&gt;+1  
(18:29) &lt;copierrj&gt;+1  
(18:29) &lt;copierrj&gt;12 november 2025, 17.00-18.00CET  
(18:36) &lt;copierrj&gt;bye  
(18:36) &lt;tfr77&gt;bye  
