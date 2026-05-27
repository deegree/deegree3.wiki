# TMC Meeting Minutes 2026-05-27

(17:01) &lt;tfr42&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:02) &lt;julianzz98&gt;hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/drz-bsic-sqx  
(17:04) - dstenger joined  
(17:04) &lt;dstenger&gt;Hi  
(17:04) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/drz-bsic-sqx  
(17:05) &lt;StephanR&gt;Meeting minutes from last tmc meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-202600513  
(17:07) - julianzz98 quit (Quit: Client closed)  
(17:10) &lt;tfr42&gt;Open tasks from last meeting;  
(17:10) &lt;tfr42&gt;how to proceed with issue https://github.com/deegree/deegree3/issues/1953  
(17:10) &lt;log-bot&gt;deegree3#1953 Build is failing due to severe error in schema document [blocks release,CI failing,CI and build]  
(17:10) &lt;log-bot&gt;deegree3#1953  tfr42 opened this issue on 2026-05-12 10:30 * updated 2026-05-13 16:20 * 5 comments  
(17:11) - julianzz98 joined  
(17:13) - copierrj joined  
(17:14) &lt;copierrj&gt;hi  
(17:14) &lt;StephanR&gt;Hi  
(17:14) &lt;StephanR&gt;https://meet.google.com/drz-bsic-sqx  
(17:16) &lt;tfr42&gt;Any other topics for today?  
(17:18) &lt;tfr42&gt;PR for Jenkins Update: https://github.com/deegree/infrastructure/pull/125  
(17:18) &lt;julianzz98&gt;PR for website https://github.com/deegree/deegree.github.io/pull/13  
(17:18) &lt;log-bot&gt;deegree.github.io#13 Publish deegree webservices 3.6.8 and deegree ogcapi 2.0.5 bugfix versions [enhancement]  
(17:18) &lt;log-bot&gt;deegree.github.io#13  julianzz98 wants to merge 3 commits (2 files) from julianzz98:pubReleaseDeegree368andOgcapi205  
(17:18) &lt;tfr42&gt;PR for deegree-ogcapi: https://github.com/deegree/deegree-ogcapi/pulls  
(17:19) &lt;julianzz98&gt;PR for deegree3 https://github.com/deegree/deegree3/pulls  
(17:20) &lt;StephanR&gt;- Infrstructure Update (OS) https://github.com/deegree/infrastructure/issues/120  
(17:21) &lt;StephanR&gt;https://github.com/deegree/deegree-jaxb-resolver  
(17:21) &lt;copierrj&gt;added a comment to the issue: https://github.com/deegree/deegree3/issues/1953#issuecomment-4555946911  
(17:22) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/b7067bc54505e892a5c48f3f2749d2d9c33cd3f9/deegree-core/deegree-core-commons/src/main/java/org/deegree/commons/xml/schema/RedirectingEntityResolver.java#L64  
(17:27) &lt;dstenger&gt;Another topic: Status of reference implementation renewal  
(17:28) &lt;tfr42&gt;https://github.com/deegree/infrastructure/pull/125  
(17:29) &lt;dstenger&gt;+1  
(17:29) &lt;julianzz98&gt;+1  
(17:29) &lt;tfr42&gt;+1  
(17:29) &lt;StephanR&gt;+1  
(17:29) &lt;copierrj&gt;+1  
(17:29) &lt;copierrj&gt;merged  
(17:29) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/207  
(17:29) &lt;log-bot&gt;deegree-ogcapi#207 Update SECURITY.md [documentation]  
(17:29) &lt;log-bot&gt;deegree-ogcapi#207  tfr42 wants to merge 1 commits (1 files) from deegree:fix/securityPolicy-2.0  
(17:29) &lt;log-bot&gt;deegree-ogcapi#207  build success at 2026-05-05 15:55 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-207/2/display/redirect  
(17:30) &lt;dstenger&gt;+1  
(17:30) &lt;tfr42&gt;+1  
(17:30) &lt;copierrj&gt;+1  
(17:30) &lt;julianzz98&gt;+1  
(17:30) &lt;copierrj&gt;merged  
(17:30) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1949  
(17:30) &lt;log-bot&gt;deegree3#1949 Update SECURITY.md with supported versions [documentation]  
(17:30) &lt;log-bot&gt;deegree3#1949  tfr42 wants to merge 1 commits (1 files) from deegree:fix/securityInfo-1825  
(17:30) &lt;log-bot&gt;deegree3#1949  build success at 2026-05-13 18:19 see https://buildserver.deegree.org/job/pull-request/job/PR-1949/9/display/redirect  
(17:30) &lt;julianzz98&gt;+1  
(17:30) &lt;copierrj&gt;+1  
(17:30) &lt;tfr42&gt;+1  
(17:30) &lt;dstenger&gt;+1  
(17:31) &lt;copierrj&gt;merged  
(17:31) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1951  
(17:31) &lt;log-bot&gt;deegree3#1951 NOT-MERGEABLE Upgraded github actions checkout and setup-java to latest versions [CI and build]  
(17:31) &lt;log-bot&gt;deegree3#1951  tfr42 wants to merge 1 commits (1 files) from deegree:fix/ghactions-3.6.8  
(17:31) &lt;log-bot&gt;deegree3#1951  build success at 2026-05-13 17:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1951/4/display/redirect  
(17:32) &lt;copierrj&gt;+1  
(17:32) &lt;dstenger&gt;+1  
(17:32) &lt;julianzz98&gt;+1  
(17:32) &lt;StephanR&gt;+1  
(17:32) &lt;tfr42&gt;+1  
(17:32) &lt;copierrj&gt;merged  
(17:34) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/124  
(17:34) &lt;copierrj&gt;+1  
(17:34) &lt;StephanR&gt;+1  
(17:34) &lt;julianzz98&gt;+1  
(17:35) &lt;tfr42&gt;+1  
(17:35) &lt;dstenger&gt;+1  
(17:35) &lt;copierrj&gt;merged  
(17:38) &lt;tfr42&gt;https://github.com/deegree/infrastructure/issues/120  
(17:49) &lt;tfr42&gt;https://github.com/deegree/infrastructure/issues/120#issuecomment-4556181399  
(17:49) &lt;julianzz98&gt;+1  
(17:51) &lt;dstenger&gt;+1  
(17:52) &lt;StephanR&gt;+1  
(17:52) &lt;copierrj&gt;+1  
(17:53) - julianzz98 quit (Quit: Client closed)  
(17:57) - julianzz98 joined  
(18:00) &lt;dstenger&gt;Short update regarding deegree reference implementations: Both RIs were successfully renewed and valid until 2027-05-09. The new badge is already displayed on deegree.org.  
(18:01) &lt;julianzz98&gt;https://github.com/deegree/deegree.github.io/pull/13  
(18:01) &lt;log-bot&gt;deegree.github.io#13 Publish deegree webservices 3.6.8 and deegree ogcapi 2.0.5 bugfix versions [enhancement]  
(18:01) &lt;log-bot&gt;deegree.github.io#13  julianzz98 wants to merge 3 commits (2 files) from julianzz98:pubReleaseDeegree368andOgcapi205  
(18:02) &lt;dstenger&gt;+1  
(18:03) &lt;StephanR&gt;+1  
(18:03) &lt;julianzz98&gt;+1  
(18:03) &lt;copierrj&gt;+1  
(18:03) &lt;copierrj&gt;merged  
(18:04) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1955  
(18:04) &lt;log-bot&gt;deegree3#1955 NOT-MERGEABLE Updated dependencies for Jaxb, Faces, Jaxen, Postgresql, slf4j, Primefaces [dependencies]  
(18:04) &lt;log-bot&gt;deegree3#1955  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/upgradeDependencies-3.6  
(18:04) &lt;log-bot&gt;deegree3#1955  build success at 2026-05-27 15:09 see https://buildserver.deegree.org/job/pull-request/job/PR-1955/1/display/redirect  
(18:04) &lt;dstenger&gt;+1  
(18:04) &lt;julianzz98&gt;+1  
(18:05) &lt;tfr42&gt;+1  
(18:05) &lt;StephanR&gt;+1  
(18:05) &lt;copierrj&gt;+1  
(18:05) &lt;copierrj&gt;merged  
(18:06) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1952  
(18:06) &lt;log-bot&gt;deegree3#1952 Support of FILTER parameters with T_BEFORE [enhancement,WFS,OGCAPI]  
(18:06) &lt;log-bot&gt;deegree3#1952  julianzz98 wants to merge 1 commits (3 files) from lat-lon:feature/cql2-T_BEFORE-1437  
(18:06) &lt;log-bot&gt;deegree3#1952  build success at 2026-05-13 17:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1952/3/display/redirect  
(18:07) &lt;dstenger&gt;+1  
(18:07) &lt;tfr42&gt;+1  
(18:07) &lt;copierrj&gt;+1  
(18:07) &lt;StephanR&gt;+1  
(18:08) &lt;julianzz98&gt;+1  
(18:08) &lt;copierrj&gt;merged  
(18:15) &lt;julianzz98&gt;Are we going to create a release for deegree-webservices? 3.6.9 ?  
(18:17) &lt;copierrj&gt;+1  
(18:17) &lt;tfr42&gt;+1  
(18:17) &lt;julianzz98&gt;+1  
(18:17) &lt;StephanR&gt;+1  
(18:17) &lt;dstenger&gt;+1  
(18:20) &lt;tfr42&gt;Ok, I will prepare the release  
(18:20) &lt;julianzz98&gt;Great  
(18:20) &lt;tfr42&gt;Next Meeting in 2 Weeks?  
(18:20) &lt;StephanR&gt;+1  
(18:20) &lt;copierrj&gt;+!  
(18:20) &lt;copierrj&gt;+1  
(18:20) &lt;copierrj&gt;10th of June  
(18:21) &lt;copierrj&gt;17:00h-18:00h CET  
(18:21) &lt;copierrj&gt;2026  
(18:21) &lt;dstenger&gt;+1  
(18:21) &lt;tfr42&gt;+1  
(18:21) &lt;julianzz98&gt;+1  
(18:21) &lt;StephanR&gt;+1  
(18:21) &lt;copierrj&gt;bye  
(18:21) &lt;tfr42&gt;bye  
(18:22) &lt;dstenger&gt;Bye  