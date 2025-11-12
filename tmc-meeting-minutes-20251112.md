# TMC Meeting Minutes 2025-11-12

(17:01) &lt;dstenger&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:02) - tfr42 joined  
(17:02) &lt;tfr42&gt;Hello  
(17:03) &lt;StephanR&gt;Hi  
(17:03) &lt;StephanR&gt;https://meet.google.com/ruv-wtuk-efx  
(17:03) &lt;julianzz98&gt;hi  
(17:04) - jmckenna joined  
(17:06) &lt;tfr42&gt;Hello and welcome to our TMC meeting  
(17:07) &lt;tfr42&gt;Chat log from our last meeting is online:  
(17:07) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20251029  
(17:09) - copierrj joined  
(17:09) &lt;copierrj&gt;hi  
(17:10) &lt;StephanR&gt;Hi  
(17:10) &lt;StephanR&gt;https://meet.google.com/ruv-wtuk-efx  
(17:11) &lt;tfr42&gt;Any open tasks from out last meeting?  
(17:11) &lt;tfr42&gt;Any open tasks from our last meeting?  
(17:12) &lt;copierrj&gt;nothing in the meeting minutes  
(17:12) &lt;StephanR&gt;No leftovers  
(17:12) &lt;tfr42&gt;The bug fix release 3.6.2 has been created  
(17:12) &lt;tfr42&gt;https://github.com/deegree/deegree3/releases/tag/deegree-3.6.2  
(17:14) &lt;copierrj&gt;https://github.com/deegree/deegree3/issues/1884#issuecomment-3469922567  
(17:14) &lt;log-bot&gt;deegree3#1884 Dependencies requiring attention [TMC discussion,contributions welcome]  
(17:14) &lt;log-bot&gt;deegree3#1884  copierrj opened this issue on 2025-10-16 07:41 * updated 2025-10-30 20:15 * 1 comments  
(17:15) &lt;tfr42&gt;To complete the release process of 3.6.2 the web site needs an update and the steps to complete the milestone on GitHub  
(17:15) &lt;tfr42&gt;As documented in https://github.com/deegree/deegree3/wiki/Releasing-deegree  
(17:17) &lt;tfr42&gt;Not yet done: email to mailing lists, posting to bluesky and mastodon, and website  
(17:17) &lt;tfr42&gt;Let's continue with issue #1884  
(17:25) &lt;tfr42&gt;The usage of shaded JARs as a dependency should be avoided. Thus the switch to weld-servlet-core is highly appreciated.  
(17:27) &lt;tfr42&gt;+1  
(17:27) &lt;StephanR&gt;+1  
(17:27) &lt;dstenger&gt;+1  
(17:29) &lt;julianzz98&gt;+1  
(17:29) &lt;tfr42&gt;OK, then let's move on, what is next on our agenda?  
(17:31) &lt;dstenger&gt;Let's continue with PRs of deegree webservices  
(17:31) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1905  
(17:31) &lt;log-bot&gt;deegree3#1905 Fixed user documentation for supported database versions [documentation]  
(17:31) &lt;log-bot&gt;deegree3#1905  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/documentationJdbc_3.6-1464  
(17:31) &lt;log-bot&gt;deegree3#1905  build success at 2025-11-12 16:25 see https://buildserver.deegree.org/job/pull-request/job/PR-1905/1/display/redirect  
(17:31) &lt;copierrj&gt;+1  
(17:31) &lt;dstenger&gt;+1  
(17:32) &lt;tfr42&gt;+1  
(17:32) &lt;StephanR&gt;+1  
(17:32) &lt;julianzz98&gt;+1  
(17:33) &lt;copierrj&gt;merged  
(17:33) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1903  
(17:33) &lt;log-bot&gt;deegree3#1903 Removed unnecessary popup flashing up in admin console [enhancement,console]  
(17:33) &lt;log-bot&gt;deegree3#1903  julianzz98 wants to merge 2 commits (11 files) from lat-lon:fix/consoleTemplateSelectionStatus-1868  
(17:33) &lt;log-bot&gt;deegree3#1903  build success at 2025-11-03 18:41 see https://buildserver.deegree.org/job/pull-request/job/PR-1903/2/display/redirect  
(17:35) &lt;julianzz98&gt;+1  
(17:35) &lt;copierrj&gt;+2  
(17:35) &lt;copierrj&gt;+2  
(17:35) &lt;copierrj&gt;+1  
(17:36) &lt;StephanR&gt;+1  
(17:37) &lt;dstenger&gt;+1  
(17:37) &lt;tfr42&gt;+1  
(17:37) &lt;copierrj&gt;merged  
(17:38) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1904  
(17:38) &lt;log-bot&gt;deegree3#1904 Bump com.microsoft.sqlserver:mssql-jdbc from 12.10.1.jre11 to 12.10.2.jre11 [dependencies,java]  
(17:38) &lt;log-bot&gt;deegree3#1904  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/com.microsoft.sqlserver-mssql-jdbc-12.10.2.jre11  
(17:38) &lt;log-bot&gt;deegree3#1904  build success at 2025-11-03 18:41 see https://buildserver.deegree.org/job/pull-request/job/PR-1904/1/display/redirect  
(17:38) &lt;tfr42&gt;Short remark about the JDBC driver for Oracle DB, the documentation says something about Jakarta APIs für ojdbc17  
(17:38) &lt;tfr42&gt;https://www.oracle.com/database/technologies/appdev/jdbc-downloads.html  
(17:40) &lt;StephanR&gt;I can have an look on this topic for the next TMC meeting, maybe dooing a check on 3.6.2  
(17:44) &lt;tfr42&gt;+1  
(17:45) &lt;copierrj&gt;+1  
(17:46) &lt;dstenger&gt;+1  
(17:46) &lt;tfr42&gt;Let's move on with the PR  
(17:46) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1904  
(17:46) &lt;copierrj&gt;+1  
(17:46) &lt;dstenger&gt;+1  
(17:46) &lt;StephanR&gt;+1  
(17:46) &lt;julianzz98&gt;+1  
(17:46) &lt;tfr42&gt;+1  
(17:47) &lt;copierrj&gt;merged  
(17:48) &lt;dstenger&gt;Let's continue with PRs of deegree ogcapi  
(17:48) &lt;dstenger&gt;https://github.com/deegree/deegree-ogcapi/pull/177  
(17:48) &lt;log-bot&gt;deegree-ogcapi#177 Migrated to Cql2FilterParser from deegree core API [enhancement]  
(17:48) &lt;log-bot&gt;deegree-ogcapi#177  lgoltz wants to merge 1 commits (18 files) from lat-lon:feature/migrateToDeegreeCql2Parser-176  
(17:48) &lt;log-bot&gt;deegree-ogcapi#177  build success at 2025-11-05 18:05 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-177/5/display/redirect  
(17:51) &lt;copierrj&gt;+1  
(17:51) &lt;dstenger&gt;+1  
(17:52) &lt;StephanR&gt;+1  
(17:52) &lt;tfr42&gt;+1  
(17:52) &lt;julianzz98&gt;+1  
(17:53) &lt;copierrj&gt;merged  
(17:57) &lt;tfr42&gt;Then I do propose to prepare a release version 2.0 of deegree ogcapi webapp.  
(17:57) &lt;copierrj&gt;+1  
(17:57) &lt;dstenger&gt;+1  
(17:58) &lt;StephanR&gt;+1  
(17:59) &lt;tfr42&gt;And as well a new bug fix release of deegree webservices 3.6.3  
(18:00) - tfr42 quit (Quit: Client closed)  
(18:00) - dstenger quit (Quit: Client closed)  
(18:00) - tfr42 joined  
(18:00) - dstenger joined  
(18:00) &lt;dstenger&gt;+1  
(18:00) &lt;copierrj&gt;+1  
(18:00) &lt;StephanR&gt;+1  
(18:00) &lt;tfr42&gt;+1  
(18:02) &lt;tfr42&gt;Ok, great. Then we will have a deegree ogcapi ready for JDK 17 and Tomcat 10+  
(18:02) &lt;copierrj&gt;🎉  
(18:04) &lt;copierrj&gt;next meeting?  
(18:10) &lt;tfr42&gt;in 2 Weeks?  
(18:11) &lt;tfr42&gt;2025-11-26 1700-1800  
(18:11) &lt;copierrj&gt;+1  
(18:11) &lt;tfr42&gt;+1  
(18:11) &lt;dstenger&gt;+1  
(18:11) &lt;julianzz98&gt;+1  
(18:11) &lt;StephanR&gt;+1  
(18:12) &lt;julianzz98&gt;bye  
(18:12) &lt;copierrj&gt;bye  
(18:12) &lt;tfr42&gt;Talk to you soon...  
(18:12) - julianzz98 quit (Quit: Client closed)  
(18:12) - copierrj quit (Quit: Client closed)  
(18:12) &lt;tfr42&gt;bye  
(18:12) &lt;dstenger&gt;Bye  
