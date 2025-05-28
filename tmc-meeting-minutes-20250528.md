# Meeting Minutes 2025-05-28

(17:00) &lt;dstenger&gt;Hi  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/qnx-hukb-jvb  
(17:02) &lt;tfr42&gt;Hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/qnx-hukb-jvb  
(17:05) &lt;tfr42&gt;Welcome to our TMC meeting  
(17:08) &lt;copierrj&gt;hi  
(17:08) &lt;StephanR&gt;Hi  
(17:08) &lt;StephanR&gt;https://meet.google.com/qnx-hukb-jvb  
(17:09) &lt;tfr42&gt;Chat log from last meeting  
(17:09) &lt;dstenger&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250514  
(17:10) &lt;tfr42&gt;Any open tasks?  
(17:10) &lt;dstenger&gt;(18:16) &lt;StephanR&gt;So regarding the question to when start the release cycle, we concluded to decide in next meeting if we want to incude the PR #1729,1730,1731,1732 and also when to create an release candidate.  
(17:11) &lt;tfr42&gt;Any other topics for todays meeting?  
(17:11) &lt;tfr42&gt;- Status of OGC compliance badge  
(17:12) &lt;dstenger&gt;- PRs for deegree3  
(17:13) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1814  
(17:14) &lt;dstenger&gt;- PRs for deegree ogcapi  
(17:14) &lt;tfr42&gt;Ok, then let's start  
(17:15) &lt;tfr42&gt;The OGC compliance badge has been updated for the current deegree webservice 3.6 and deegree ogcapi 1.3.  
(17:17) &lt;copierrj&gt;great!  
(17:18) &lt;dstenger&gt;This wiki site was updated: https://github.com/deegree/deegree3/wiki/OGC-reference-implementation  
(17:20) &lt;dstenger&gt;It includes links to the products, badges and details about test executions.  
(17:21) &lt;dstenger&gt;Let's continue with PRs  
(17:21) &lt;tfr42&gt;Then let's start with open PR  
(17:21) &lt;tfr42&gt;For deegree ogcapi we have  
(17:21) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/155  
(17:21) &lt;log-bot&gt;deegree-ogcapi#155 Removed invalid Content-Encoding header [bug]  
(17:21) &lt;log-bot&gt;deegree-ogcapi#155  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/invalidContentEncoding-429  
(17:21) &lt;log-bot&gt;deegree-ogcapi#155  build success at 2025-05-15 12:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-155/1/display/redirect  
(17:21) &lt;julianzz98&gt;+1  
(17:21) &lt;copierrj&gt;+1  
(17:22) &lt;dstenger&gt;+1  
(17:23) &lt;StephanR&gt;+1  
(17:23) &lt;tfr42&gt;+1  
(17:25) &lt;copierrj&gt;merged  
(17:25) &lt;tfr42&gt;That's all for deegree ogcapi.  
(17:26) &lt;tfr42&gt;I do propose to create a bugfix release 1.3.6  
(17:26) &lt;dstenger&gt;+1  
(17:26) &lt;copierrj&gt;+1  
(17:26) &lt;StephanR&gt;+1  
(17:26) &lt;tfr42&gt;Ok, then let's continue with PR for deegree webservices  
(17:26) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1820  
(17:26) &lt;log-bot&gt;deegree3#1820 Upgraded spring, spring-boot, xmlunit, commons-fileupload2-jakarta-servlet6 dependencies [dependencies]  
(17:26) &lt;log-bot&gt;deegree3#1820  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/upgradeDependencies-XPLANBOX-3573  
(17:26) &lt;log-bot&gt;deegree3#1820  build success at 2025-05-28 15:14 see https://buildserver.deegree.org/job/pull-request/job/PR-1820/2/display/redirect  
(17:27) &lt;dstenger&gt;+1  
(17:27) &lt;copierrj&gt;+1  
(17:27) &lt;StephanR&gt;+1  
(17:27) &lt;julianzz98&gt;+1  
(17:27) &lt;tfr42&gt;+1  
(17:27) &lt;copierrj&gt;merged  
(17:28) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1815  
(17:28) &lt;log-bot&gt;deegree3#1815 Upgraded JDBC driver for MS SQL Server to v12.10 (3.6) [dependencies]  
(17:28) &lt;log-bot&gt;deegree3#1815  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/mssqldriver-1812  
(17:28) &lt;log-bot&gt;deegree3#1815  build success at 2025-05-19 13:08 see https://buildserver.deegree.org/job/pull-request/job/PR-1815/1/display/redirect  
(17:28) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1816  
(17:28) &lt;log-bot&gt;deegree3#1816 Upgraded JDBC driver for MS SQL Server to v12.10 (3.5) [dependencies]  
(17:28) &lt;log-bot&gt;deegree3#1816  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/mssqldriver_3.5-1812  
(17:28) &lt;log-bot&gt;deegree3#1816  build success at 2025-05-20 22:58 see https://buildserver.deegree.org/job/pull-request/job/PR-1816/1/display/redirect  
(17:29) &lt;dstenger&gt;+1  
(17:29) &lt;tfr42&gt;+1  
(17:29) &lt;julianzz98&gt;+1  
(17:29) &lt;copierrj&gt;0  
(17:30) &lt;StephanR&gt;+1  
(17:30) &lt;copierrj&gt;both merged  
(17:30) &lt;tfr42&gt;The support matrix has been updated https://github.com/deegree/deegree3/wiki/End-of-Life-and-Support-Matrix  
(17:38) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1818  
(17:38) &lt;log-bot&gt;deegree3#1818 Fixed SQL Server dialect for statements using paging (3.6) [bug,core]  
(17:38) &lt;log-bot&gt;deegree3#1818  lgoltz wants to merge 1 commits (5 files) from lat-lon:fix/mssqlOffsetFetchSql-3.6-466  
(17:38) &lt;log-bot&gt;deegree3#1818  build success at 2025-05-28 11:09 see https://buildserver.deegree.org/job/pull-request/job/PR-1818/1/display/redirect  
(17:38) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1819  
(17:38) &lt;log-bot&gt;deegree3#1819 Fixed SQL Server dialect for statements using paging (3.5) [bug,core]  
(17:38) &lt;log-bot&gt;deegree3#1819  lgoltz wants to merge 1 commits (5 files) from lat-lon:fix/mssqlOffsetFetchSql-466  
(17:38) &lt;log-bot&gt;deegree3#1819  build success at 2025-05-28 11:19 see https://buildserver.deegree.org/job/pull-request/job/PR-1819/1/display/redirect  
(17:39) &lt;copierrj&gt;0  
(17:51) &lt;dstenger&gt;+1 (other dialects should not be affected as code was copied from SQLFeatureStore to dialects)  
(17:55) &lt;StephanR&gt;+1  
(17:55) &lt;julianzz98&gt;+1  
(17:55) &lt;tfr42&gt;+1  
(17:56) &lt;copierrj&gt;both merged  
(17:56) &lt;julianzz98&gt;I will try to create a setup including all supported databases (postgres, mssql and oracle) to check that the dialects are working  
(17:57) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1814  
(17:57) &lt;log-bot&gt;deegree3#1814 Fixed non-transparant WMS output [bug,WMS]  
(17:57) &lt;log-bot&gt;deegree3#1814  copierrj wants to merge 1 commits (1 files) from IDgis:fix_non_transparant_wms_output  
(17:57) &lt;log-bot&gt;deegree3#1814  build success at 2025-05-16 15:04 see https://buildserver.deegree.org/job/pull-request/job/PR-1814/1/display/redirect  
(18:05) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/main/deegree-core/deegree-core-style/src/main/java/org/deegree/style/utils/ImageUtils.java  
(18:13) &lt;dstenger&gt;0  
(18:16) &lt;StephanR&gt;0 (will write a comment on the PR)  
(18:17) &lt;tfr42&gt;0  
(18:25) &lt;tfr42&gt;Let's postpone the decision on PR 1814 to the next meeting. A comment will be added to the PR  
(18:27) &lt;tfr42&gt;Regarding the preparation of the Release Candidate for 3.6 we will decide next TMC about the PR currently planned for 3.6.   
(18:27) &lt;tfr42&gt;Any PR which is not ready to merge will either go into a later bug fix release or postponed to 3.7  
(18:27) &lt;copierrj&gt;+1  
(18:27) &lt;StephanR&gt;+1  
(18:28) &lt;julianzz98&gt;+1  
(18:28) &lt;dstenger&gt;+1  
(18:30) &lt;tfr42&gt;Ok, greate  
(18:31) &lt;tfr42&gt;Just for information some OpenJDK 17 builds are going into EoL in Oct 2026, according to https://endoflife.date/  
(18:32) &lt;tfr42&gt;An upgrade to JDK21 (forseen for deegree 3.7) is needed soon.  
(18:32) &lt;StephanR&gt;So next TMC meeting 2025-05-18 17:00-18:00 ?  
(18:35) &lt;tfr42&gt;+1  
(18:35) &lt;StephanR&gt;+1  
(18:35) &lt;copierrj&gt;+1  
(18:36) &lt;dstenger&gt;-1 (wrong month)  
(18:36) &lt;StephanR&gt;So next TMC meeting 2025-06-11 17:00-18:00 ?  
(18:36) &lt;copierrj&gt;+1  
(18:36) &lt;dstenger&gt;+1  
(18:36) &lt;julianzz98&gt;+1  
(18:36) &lt;StephanR&gt;+1  
(18:36) &lt;tfr42&gt;0 (I won't be able to attend)  
(18:39) &lt;tfr42&gt;Ok, thanks  
(18:39) &lt;tfr42&gt;See you soon  
(18:39) &lt;copierrj&gt;see you later  
(18:39) &lt;copierrj&gt;bye  
(18:39) &lt;julianzz98&gt;bye  
(18:39) &lt;StephanR&gt;talk to you in 2 weeks  
