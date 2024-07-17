# Meeting Minutes 2024-07-17

(17:02) &lt;stenger&gt;Hi  
(17:02) &lt;copierrj&gt;hi  
(17:02) &lt;StephanR2&gt;Hi  
(17:02) &lt;StephanR2&gt;https://meet.google.com/uhe-busi-oyy  
(17:06) &lt;stenger&gt;Let's start, what is on the agenda today?  
(17:07) &lt;StephanR&gt;Meeting minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240703  
(17:07) &lt;StephanR&gt;Infrastructure Issue https://github.com/deegree/infrastructure/pull/99  
(17:08) &lt;stenger&gt;Recap of FOSS4GE  
(17:08) &lt;stenger&gt;deegree-ogcapi pull requests  
(17:08) &lt;stenger&gt;infrastructure pull requests  
(17:09) &lt;stenger&gt;deegree3 pull requests  
(17:11) &lt;stenger&gt;Let's start with recap of FOSS4GE  
(17:18) &lt;stenger&gt;30 - 40 participants at deegree talk, two questions about deegree OGC API, a good conference in general  
(17:18) &lt;julianzz98&gt;Great!  
(17:18) - tfr42 quit (Ping timeout: 245 seconds)  
(17:21) &lt;stenger&gt;https://aucklandunlimited.com/news/auckland-wins-bid-to-host-the-2025-foss4g-conference  
(17:27) &lt;stenger&gt;Recordings of talks: https://foss4ge.television.ee/  
(17:28) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/99  
(17:29) &lt;StephanR&gt;https://github.com/deegree/infrastructure/blob/faad2232f53873e6641036d44c36c46748940a7e/docker/.env#L11-L12  
(17:29) &lt;StephanR&gt;OGCRI_A_VERSION=3.5.6  
(17:29) &lt;StephanR&gt;OGCRI_B_VERSION=3.5.0  
(17:31) &lt;stenger&gt;Current RI: https://cite.deegree.org/deegree-webservices-3.5.6/  
(17:32) &lt;copierrj&gt;+1  
(17:32) &lt;StephanR&gt;+1  
(17:32) &lt;stenger&gt;+1  
(17:32) &lt;copierrj&gt;emrged  
(17:32) &lt;copierrj&gt;merged  
(17:34) &lt;stenger&gt;https://github.com/deegree/infrastructure/pull/100  
(17:34) &lt;stenger&gt;+1  
(17:34) &lt;copierrj&gt;+1  
(17:35) &lt;julianzz98&gt;+1  
(17:35) &lt;StephanR&gt;+1  
(17:35) &lt;copierrj&gt;merged  
(17:37) &lt;StephanR&gt;jenkins container has been recated and login was possible  
(17:37) &lt;copierrj&gt;great!  
(17:37) &lt;stenger&gt;Let's continue with deegree OGCAPI pull requests  
(17:37) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/pull/124  
(17:37) &lt;log-bot&gt;deegree-ogcapi#124 Fixed logging by downgrading slf4j version, upgrade deegree version [bug,dependencies]  
(17:37) &lt;log-bot&gt;deegree-ogcapi#124  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/loggingUpgradeDeegree-191  
(17:37) &lt;log-bot&gt;deegree-ogcapi#124  build success at 2024-07-08 14:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-124/1/display/redirect  
(17:40) &lt;stenger&gt;https://github.com/deegree/deegree3/blob/deegree-3.5.8/pom.xml  
(17:40) &lt;stenger&gt;&lt;slf4j.version&gt;1.7.36&lt;/slf4j.version&gt;  
(17:42) &lt;copierrj&gt;+1  
(17:43) &lt;stenger&gt;+1  
(17:44) &lt;StephanR&gt;https://github.com/deegree/deegree-ogcapi/blob/7abac88d5b2e599d94d543143fa2ef87293143ef/pom.xml#L790  
(17:44) &lt;StephanR&gt;https://mvnrepository.com/artifact/org.apache.logging.log4j/log4j-slf4j2-impl  
(17:45) &lt;copierrj&gt;added request for info: https://github.com/deegree/deegree-ogcapi/pull/124#issuecomment-2233633287  
(17:49) &lt;StephanR&gt;+1  
(17:49) &lt;julianzz98&gt;+1  
(17:49) &lt;copierrj&gt;merged  
(17:49) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/pull/118  
(17:49) &lt;log-bot&gt;deegree-ogcapi#118 NOT-MERGEABLE Support of FILTER parameters with INTERSECTS [feature]  
(17:49) &lt;log-bot&gt;deegree-ogcapi#118  lgoltz wants to merge 11 commits (20 files) from lat-lon:feature/filterWithIntersects-9567  
(17:49) &lt;log-bot&gt;deegree-ogcapi#118  build success at 2024-07-08 14:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-118/5/display/redirect  
(17:54) &lt;copierrj&gt;+1  
(17:54) &lt;julianzz98&gt;+1  
(17:55) &lt;stenger&gt;+1  
(17:56) &lt;StephanR&gt;+1  
(17:56) &lt;copierrj&gt;merged  
(17:56) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/pull/122  
(17:56) &lt;log-bot&gt;deegree-ogcapi#122 NOT-MERGEABLE Fixes mixing of feature stores [bug]  
(17:56) &lt;log-bot&gt;deegree-ogcapi#122  lgoltz wants to merge 1 commits (6 files) from lat-lon:fix/featureStoreMixing-189  
(17:56) &lt;log-bot&gt;deegree-ogcapi#122  build success at 2024-07-04 14:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-122/1/display/redirect  
(18:01) &lt;stenger&gt;+1  
(18:01) &lt;julianzz98&gt;+1  
(18:01) &lt;copierrj&gt;+1  
(18:01) &lt;stenger&gt;however, there are formatting issues  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;copierrj&gt;we should make an issue on those formatting issues  
(18:02) &lt;copierrj&gt;preferred solution: enable formatting enforcing maven plugin  
(18:02) &lt;copierrj&gt;like in the deegree3 main project  
(18:03) &lt;copierrj&gt;merged  
(18:04) &lt;StephanR&gt;Reference to deegree3 https://github.com/deegree/deegree3/blob/3cda708b3e1b4a407d0c66f4c84c3075db8b5e66/pom.xml#L399-L411  
(18:06) &lt;stenger&gt;Issue for formatting was created: https://github.com/deegree/deegree-ogcapi/issues/125  
(18:06) &lt;log-bot&gt;deegree-ogcapi#125 Introduce spring-javaformat-maven-plugin as used in deegree3 [enhancement]  
(18:06) &lt;log-bot&gt;deegree-ogcapi#125  dstenger opened this issue on 2024-07-17 16:05 * updated 2024-07-17 16:05 * 0 comments  
(18:06) &lt;StephanR&gt;great !  
(18:06) &lt;julianzz98&gt;Thank you!  
(18:06) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/pull/123  
(18:06) &lt;log-bot&gt;deegree-ogcapi#123 NOT-MERGEABLE Improved layout of Items and Item view [enhancement]  
(18:06) &lt;log-bot&gt;deegree-ogcapi#123  lgoltz wants to merge 1 commits (2 files) from lat-lon:feature/truncateTextsAddedBreaks-188  
(18:06) &lt;log-bot&gt;deegree-ogcapi#123  build success at 2024-07-04 14:50 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-123/1/display/redirect  
(18:07) &lt;copierrj&gt;-+0  
(18:09) &lt;julianzz98&gt;+1  
(18:09) &lt;stenger&gt;+1  
(18:10) &lt;StephanR&gt;+1  
(18:10) &lt;copierrj&gt;merge  
(18:11) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/issues/71  
(18:11) &lt;log-bot&gt;deegree-ogcapi#71 Build and release deegree OGC API v1.3 [build,inProgress]  
(18:11) &lt;log-bot&gt;deegree-ogcapi#71  tfr42 opened this issue on 2023-01-02 19:00 * updated 2024-06-05 11:34 * 0 comments  
(18:12) &lt;stenger&gt;postponed  
(18:12) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/issues/100  
(18:12) &lt;log-bot&gt;deegree-ogcapi#100 Requesting features with BBOX returns features outside BBOX [bug]  
(18:12) &lt;log-bot&gt;deegree-ogcapi#100  dstenger opened this issue on 2023-07-12 13:39 * updated 2024-05-16 12:59 * 2 comments  
(18:13) &lt;stenger&gt;postponed  
(18:15) &lt;copierrj&gt;next meeting: 14th?  
(18:15) &lt;stenger&gt;of August  
(18:15) &lt;StephanR&gt;Next meeting 2024-08-14 17:00 - 18:00 CEST?  
(18:15) &lt;stenger&gt;+1  
(18:15) &lt;copierrj&gt;+1  
(18:15) &lt;StephanR&gt;+1  
(18:17) &lt;copierrj&gt;see you later!  
(18:17) &lt;copierrj&gt;bye  
