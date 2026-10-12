# TMC Meeting Minutes 2026-09-16

(14:59) &lt;dstenger&gt; Hi  
(15:00) &lt;dstenger&gt; Hi  
(15:00) &lt;julianzz98&gt; hi  
(15:01) &lt;StephanR&gt; Hi  
(15:02) &lt;StephanR&gt; https://meet.google.com/qtp-yyeb-ftv  
(15:07) &lt;copierrj&gt; hi  
(15:07) &lt;StephanR&gt; Hi  
(15:07) &lt;StephanR&gt; https://meet.google.com/qtp-yyeb-ftv  
(15:09) &lt;StephanR&gt; Meeting Minutes from last Meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260902  
(15:09) &lt;dstenger&gt; Are there any leftovers?  
(15:09) &lt;copierrj&gt; https://github.com/deegree/deegree3/pull/1975  
(15:09) &lt;log-bot&gt; deegree3#1975 Enhanced SldProvider to allow specific implementations retrieving values for SLD parameter [enhancement,WMS]  
(15:09) &lt;log-bot&gt; deegree3#1975  lgoltz wants to merge 1 commits (3 files) from lat-lon:feature/sldProvider-XPLANBOX-5140  
(15:09) &lt;log-bot&gt; deegree3#1975  build success at 2026-09-03 20:45 see https://buildserver.deegree.org/job/pull-request/job/PR-1975/3/display/redirect  
(15:13) &lt;StephanR&gt; ExternalResourceChecker.isAllowed(url)  
(15:57) &lt;tfr42&gt; Next code sprint and meeting in person is planned for end of Nev 2026  
(15:57) &lt;tfr42&gt; 25th to 27 Nov in Essen at the UPH  
(15:57) &lt;julianzz98&gt; 8)  
(15:58) &lt;dstenger&gt; +1  
(15:59) &lt;StephanR&gt; +1  
(15:59) &lt;copierrj&gt; +1  
(15:59) &lt;julianzz98&gt; +9  
(15:59) &lt;julianzz98&gt; +0  
(15:59) &lt;tfr42&gt; I will send a request for sponsoring to the FOSSGIS  
(16:00) &lt;StephanR&gt; Great  
(16:00) &lt;dstenger&gt; https://github.com/deegree/deegree3/issues/1980  
(16:00) &lt;log-bot&gt; deegree3#1980 UUIDGenerator does not work with PostgreSQL `uuid` column [enhancement,core]  
(16:00) &lt;log-bot&gt; deegree3#1980  DanielMcKracken opened this issue on 2026-09-09 06:39 * updated 2026-09-10 10:39 * 0 comments  
(16:13) &lt;StephanR&gt; https://download.deegree.org/documentation/3.6.11/html/#_customizing_the_mapping_between_columns_and_properties  
(16:14) &lt;StephanR&gt; https://download.deegree.org/documentation/3.6.11/html/#anchor-appendix-customconverter  
(16:15) &lt;StephanR&gt; These are the references to customizing in the documentation  
(16:17) &lt;StephanR&gt; https://download.deegree.org/documentation/3.6.11/html/#_transactions_and_feature_id_generation  
(16:18) &lt;copierrj&gt; https://download.deegree.org/documentation/3.6.11/html/#_uuid_generator  
(16:23) &lt;copierrj&gt; The PostgreSQL `uuid` data type is currently not supported by the `UUIDGenerator` as documented in the handbook: https://download.deegree.org/documentation/3.6.11/html/  
#_uuid_generator  
(16:23) &lt;copierrj&gt; To support a type like `uuid` would require extending the `SQLDialect` concept of deegree to add support for explicit handling of database column data type. At the mome  
nt deegree only knows how to map XML types to standard JDBC/SQL data types.  
(16:25) &lt;dstenger&gt; +1  
(16:26) &lt;tfr42&gt; +1  
(16:26) &lt;StephanR&gt; +1  
(16:26) &lt;copierrj&gt; next meeting: 30th?  
(16:26) &lt;julianzz98&gt; +1  
(16:26) &lt;tfr42&gt; +1  
(16:26) &lt;julianzz98&gt; +1  
(16:26) &lt;StephanR&gt; +1  
(16:26) &lt;dstenger&gt; +1  
(16:26) &lt;copierrj&gt; +1  
(16:27) &lt;copierrj&gt; bye  
(16:28) &lt;julianzz98&gt; bye  
(16:31) &lt;dstenger&gt; Bye  


*NOTE:* Timestamps are in UTC and not in local time.