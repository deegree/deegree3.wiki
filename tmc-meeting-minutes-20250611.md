# Meeting Minutes 2025-06-11

17:02 &lt;StephanR&gt; Hi  
17:03 - dstenger joined  
17:03 &lt;dstenger&gt; Hi  
17:03 &lt;dstenger&gt; Hi  
17:05 &lt;StephanR&gt; https://meet.google.com/cuh-vtvi-srz  
17:09 - copierrj joined  
17:09 &lt;copierrj&gt; hi  
17:09 &lt;StephanR&gt; Hi  
17:09 &lt;StephanR&gt; https://meet.google.com/cuh-vtvi-srz  
17:11 &lt;StephanR&gt; Meeting Minutes from last meeting: https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250528  
17:18 &lt;dstenger&gt; Any leftovers from last meeting?  
17:19 &lt;dstenger&gt; At the end of the meeting we should vote if a RC of deegree webservices is created.  
17:19 &lt;dstenger&gt; Let's collect topics for this meeting.  
17:19 &lt;StephanR&gt; - Decision on blocking pull request for 3.6  
17:20 &lt;dstenger&gt; - PRs relevant for deegree webservices 3.6 RC  
17:21 &lt;dstenger&gt; - PRs for deegree ogcapi  
17:22 &lt;dstenger&gt; - If time is left, we can discuss new issues in deegree3 tracker  
17:23 &lt;dstenger&gt; Lets start with decision on blocking pull request for 3.6  
17:24 &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/1732  
17:24 &lt;log-bot&gt; deegree3#1732 Enhanced bbox requests without geometry property to consider all geometry properties (3.6) [enhancement,needs discussion,breaking]  
17:24 &lt;log-bot&gt; deegree3#1732  lgoltz wants to merge 3 commits (14 files) from lat-lon:feature/multipleGeomProperties-9885-32-3.6  
17:24 &lt;log-bot&gt; deegree3#1732  build success at 2025-06-10 17:51 see https://buildserver.deegree.org/job/pull-request/job/PR-1732/26/display/redirect  
17:29 &lt;dstenger&gt; +1  
17:30 &lt;copierrj&gt; +1  
17:32 &lt;julianzz98&gt; +1  
17:34 &lt;StephanR&gt; +1  
17:38 &lt;copierrj&gt; merged  
17:39 &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/1731  
17:39 &lt;log-bot&gt; deegree3#1731 Added calculation of the bounding box across multiple geometry columns for PostgreSQL (3.6) [enhancement,WFS]  
17:39 &lt;log-bot&gt; deegree3#1731  lgoltz wants to merge 4 commits (6 files) from lat-lon:feature/calvEnvelopeMultipleBbox-9727-30-3.6  
17:39 &lt;log-bot&gt; deegree3#1731  build success at 2025-06-10 18:08 see https://buildserver.deegree.org/job/pull-request/job/PR-1731/27/display/redirect  
17:39 &lt;julianzz98&gt; +1  
17:42 &lt;dstenger&gt; +1  
17:45 &lt;copierrj&gt; +1  
17:47 &lt;StephanR&gt; +1  
17:47 &lt;copierrj&gt; merged  
17:48 &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/1817  
17:48 &lt;log-bot&gt; deegree3#1817 Added vendor specific parameter CQL2_FILTER to WMS [enhancement,WMS]  
17:48 &lt;log-bot&gt; deegree3#1817  lgoltz wants to merge 5 commits (16 files) from lat-lon:feature/cql2-XPLANBOX-3936  
17:48 &lt;log-bot&gt; deegree3#1817  build success at 2025-06-10 17:34 see https://buildserver.deegree.org/job/pull-request/job/PR-1817/3/display/redirect  
17:50 &lt;dstenger&gt; CQL2 standard: https://docs.ogc.org/is/21-065r2/21-065r2.html  
17:51 &lt;dstenger&gt; https://www.ogc.org/standards/cql2/  
17:53 &lt;copierrj&gt; https://docs.geoserver.org/latest/en/user/tutorials/cql/cql_tutorial.html  
17:55 &lt;dstenger&gt; https://docs.ogc.org/is/19-079r2/19-079r2.html#_cql2_functions  
18:00 &lt;dstenger&gt; +1  
18:01 &lt;copierrj&gt; +1  
18:01 &lt;julianzz98&gt; +1  
18:03 &lt;StephanR&gt; +1  
18:05 &lt;copierrj&gt; merged  
18:06 &lt;dstenger&gt; New issue for investigation of antlr version 3 and 4: https://github.com/deegree/deegree3/issues/1824  
18:06 &lt;log-bot&gt; deegree3#1824 Migrate antlr library to version 4  
18:06 &lt;log-bot&gt; deegree3#1824  dstenger opened this issue on 2025-06-11 16:05 * updated 2025-06-11 16:05 * 0 comments  
18:06 &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/1821  
18:06 &lt;log-bot&gt; deegree3#1821 Upgraded dependencies commons-dbcp2, weld-servlet-shaded, primefaces-extensions to latest bugfix version [dependencies]  
18:06 &lt;log-bot&gt; deegree3#1821  tfr42 wants to merge 1 commits (3 files) from lat-lon:fix/consoleDependencies-1464  
18:06 &lt;log-bot&gt; deegree3#1821  build success at 2025-05-28 20:11 see https://buildserver.deegree.org/job/pull-request/job/PR-1821/1/display/redirect  
18:07 &lt;dstenger&gt; +1  
18:07 &lt;copierrj&gt; +1  
18:07 &lt;StephanR&gt; +1  
18:08 &lt;copierrj&gt; merged  
18:08 &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/1823  
18:08 &lt;log-bot&gt; deegree3#1823 Bump org.postgresql:postgresql from 42.7.5 to 42.7.7 [dependencies,java]  
18:08 &lt;log-bot&gt; deegree3#1823  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.postgresql-postgresql-42.7.7  
18:08 &lt;log-bot&gt; deegree3#1823  build success at 2025-06-11 15:34 see https://buildserver.deegree.org/job/pull-request/job/PR-1823/1/display/redirect  
18:08 &lt;copierrj&gt; +1  
18:08 &lt;dstenger&gt; +1  
18:08 &lt;StephanR&gt; +1  
18:09 &lt;copierrj&gt; merged  
18:09 &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/1814  
18:09 &lt;log-bot&gt; deegree3#1814 NOT-MERGEABLE Fixed non-transparant WMS output [bug,WMS]  
18:09 &lt;log-bot&gt; deegree3#1814  copierrj wants to merge 1 commits (1 files) from IDgis:fix_non_transparant_wms_output  
18:09 &lt;log-bot&gt; deegree3#1814  build success at 2025-05-28 17:41 see https://buildserver.deegree.org/job/pull-request/job/PR-1814/2/display/redirect  
18:15 &lt;copierrj&gt; i'll have a look into this issue soon  
18:16 - dstenger quit (Quit: Client closed)  
18:16 - dstenger joined  
18:21 &lt;dstenger&gt; Do you agree that all issues/PRs listed on https://github.com/deegree/deegree3/milestone/68 do not block the RC of 3.6?  
18:21 &lt;dstenger&gt; +1  
18:21 &lt;StephanR&gt; +1  
18:21 &lt;julianzz98&gt; +1  
18:21 &lt;copierrj&gt; +1  
18:22 &lt;dstenger&gt; Torsten joined via telephone and also voted with +1  
18:23 &lt;dstenger&gt; So, the final decision is that deegree webservices 3.6.0-RC1 will be created.  
18:23 &lt;dstenger&gt; +1  
18:23 &lt;StephanR&gt; +1 Great ;)  
18:25 &lt;StephanR&gt; Next TMC meeting 2025-06-25 17:00-18:00 ?  
18:25 &lt;copierrj&gt; +1  
18:25 &lt;dstenger&gt; +1  
18:26 &lt;julianzz98&gt; I wont attend, since I am on vacation  
18:26 - julianzz98 quit (Quit: Client closed)  
18:28 &lt;copierrj&gt; bye  
