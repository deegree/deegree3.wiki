# TMC Meeting Minutes 2026-08-05

(17:00) &lt;julianzz98&gt;Hi  
(17:00) &lt;StephanR&gt;Hi  
(17:00) &lt;dstenger&gt;Hi  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/qwu-kwhf-cym  
(17:08) &lt;dstenger&gt;Are there any leftovers from last meeting?  
(17:08) &lt;StephanR&gt;Meeting minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260722  
(17:09) &lt;dstenger&gt;I do not see any leftovers. Releases with security fixes were created.  
(17:09) &lt;dstenger&gt;Then let's collect for this meeting  
(17:09) - copierrj joined  
(17:09) &lt;copierrj&gt;hi  
(17:09) &lt;julianzz98&gt;hi  
(17:09) &lt;StephanR&gt;Hi  
(17:09) &lt;StephanR&gt;https://meet.google.com/qwu-kwhf-cym  
(17:09) &lt;julianzz98&gt;PRs:  
(17:09) &lt;julianzz98&gt;- https://github.com/deegree/deegree3/pull/1967  
(17:09) &lt;julianzz98&gt;- https://github.com/deegree/deegree3/pull/1963  
(17:09) &lt;log-bot&gt;deegree3#1967 Fixed CQL2 filter &lt;, &lt;=, &gt; , &gt;= [bug,WMS,OGCAPI]  
(17:09) &lt;log-bot&gt;deegree3#1967  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/cqlFilterGreaterLessThan-1543  
(17:09) &lt;log-bot&gt;deegree3#1967  build success at 2026-07-23 14:00 see https://buildserver.deegree.org/job/pull-request/job/PR-1967/7/display/redirect  
(17:09) &lt;log-bot&gt;deegree3#1963 Fix invalid GML because of nil properties in choice with minOccurs=0 [WFS,OGCAPI]  
(17:10) &lt;log-bot&gt;deegree3#1963  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/nilPropertiesInChoice-1544  
(17:10) &lt;log-bot&gt;deegree3#1963  build success at 2026-07-23 14:25 see https://buildserver.deegree.org/job/pull-request/job/PR-1963/8/display/redirect  
(17:11) &lt;tfr42&gt;From last meeting   
(17:11) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260722  
(17:11) &lt;tfr42&gt;no open task  
(17:11) &lt;tfr42&gt;We have released the following versions  
(17:11) &lt;tfr42&gt;deegree webservices 3.6.10  
(17:13) &lt;tfr42&gt;https://github.com/deegree/deegree3/releases/tag/deegree-3.6.10  
(17:13) &lt;tfr42&gt;3.5.18  
(17:13) &lt;tfr42&gt;https://github.com/deegree/deegree3/releases#release-deegree-3.5.18  
(17:14) &lt;tfr42&gt;deegree ogcapi 2.0.6  
(17:15) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-2.0.6  
(17:15) &lt;tfr42&gt;1.3.10  
(17:15) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-1.3.10  
(17:19) &lt;tfr42&gt;The security advisory https://github.com/deegree/deegree3/security/advisories/GHSA-6f8q-rv7c-9cww has been published  
(17:19) &lt;tfr42&gt;An CVE has been requested on GitHub  
(17:21) &lt;dstenger&gt;New issue: https://github.com/deegree/deegree3/issues/1974  
(17:21) &lt;log-bot&gt;deegree3#1974 Possible bug when calculating the size of external legend graphics  
(17:21) &lt;log-bot&gt;deegree3#1974  MathiasLuecker opened this issue on 2026-08-05 14:20 * updated 2026-08-05 15:21 * 1 comments  
(17:27) &lt;tfr42&gt;https://github.com/deegree/deegree3/security/advisories/GHSA-r8fp-9pvf-5q6f  
(17:27) &lt;tfr42&gt;is published now  
(17:27) &lt;tfr42&gt;CVE requested   
(17:28) &lt;copierrj&gt;👍  
(17:31) &lt;julianzz98&gt;I can create a PR for the website listing the new security fix versions  
(17:32) &lt;tfr42&gt;+1  
(17:32) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1974  
(17:33) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1912#issuecomment-3750611449  
(17:33) &lt;log-bot&gt;deegree3#1912 CLOSED NOT-MERGEABLE Fixed requesting of legend graphics each time the capabilities are requested [WMS]  
(17:33) &lt;log-bot&gt;deegree3#1912  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/legendSize-1105  
(17:33) &lt;log-bot&gt;deegree3#1912  build success at 2025-12-15 06:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1912/1/display/redirect  
(17:38) &lt;tfr42&gt;Let's continue with open PR  
(17:39) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1963  
(17:39) &lt;log-bot&gt;deegree3#1963 Fix invalid GML because of nil properties in choice with minOccurs=0 [WFS,OGCAPI]  
(17:39) &lt;log-bot&gt;deegree3#1963  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/nilPropertiesInChoice-1544  
(17:39) &lt;log-bot&gt;deegree3#1963  build success at 2026-07-23 14:25 see https://buildserver.deegree.org/job/pull-request/job/PR-1963/8/display/redirect  
(17:44) &lt;StephanR&gt;+1  
(17:44) &lt;copierrj&gt;+1  
(17:45) &lt;tfr42&gt;+1  
(17:45) &lt;dstenger&gt;+1  
(17:46) &lt;copierrj&gt;merged  
(17:46) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1964  
(17:46) &lt;log-bot&gt;deegree3#1964 NOT-MERGEABLE Upgraded FastInfoset to 2.1.1 [dependencies]  
(17:46) &lt;log-bot&gt;deegree3#1964  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/upgradeFastInfoSet  
(17:46) &lt;log-bot&gt;deegree3#1964  build success at 2026-07-23 14:24 see https://buildserver.deegree.org/job/pull-request/job/PR-1964/7/display/redirect  
(17:47) &lt;copierrj&gt;+1  
(17:47) &lt;tfr42&gt;+1  
(17:47) &lt;StephanR&gt;+1  
(17:47) &lt;julianzz98&gt;+1  
(17:47) &lt;copierrj&gt;merged  
(17:48) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1965  
(17:48) &lt;log-bot&gt;deegree3#1965 NOT-MERGEABLE Upgraded dependencies logback, spring-boot, xmlunit, commons-io, commons-codec, postgresql, ehcache, gson, auto-service, extra-enforcer-rules to latest versions [dependencies]  
(17:48) &lt;log-bot&gt;deegree3#1965  lgoltz wants to merge 2 commits (1 files) from lat-lon:fix/dependenciesUpdate_3.6.10_1  
(17:49) &lt;copierrj&gt;+1  
(17:49) &lt;tfr42&gt;+1  
(17:50) &lt;julianzz98&gt;+1  
(17:50) &lt;StephanR&gt;+1  
(17:50) &lt;dstenger&gt;+1  
(17:50) &lt;copierrj&gt;merged  
(17:51) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1968  
(17:51) &lt;log-bot&gt;deegree3#1968 NOT-MERGEABLE Bump ch.qos.logback:logback-core from 1.5.34 to 1.5.35 [dependencies,java]  
(17:51) &lt;log-bot&gt;deegree3#1968  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/ch.qos.logback-logback-core-1.5.35  
(17:51) &lt;log-bot&gt;deegree3#1968  build success at 2026-07-23 13:59 see https://buildserver.deegree.org/job/pull-request/job/PR-1968/6/display/redirect  
(17:51) &lt;tfr42&gt;it is obsolet  
(17:52) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1967  
(17:52) &lt;log-bot&gt;deegree3#1967 Fixed CQL2 filter &lt;, &lt;=, &gt; , &gt;= [bug,WMS,OGCAPI]  
(17:52) &lt;log-bot&gt;deegree3#1967  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/cqlFilterGreaterLessThan-1543  
(17:52) &lt;log-bot&gt;deegree3#1967  build success at 2026-07-23 14:00 see https://buildserver.deegree.org/job/pull-request/job/PR-1967/7/display/redirect  
(17:53) &lt;copierrj&gt;+1  
(17:54) &lt;dstenger&gt;+1  
(17:54) &lt;StephanR&gt;+1  
(17:54) &lt;julianzz98&gt;+1  
(17:55) &lt;copierrj&gt;merged  
(17:55) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1972  
(17:55) &lt;log-bot&gt;deegree3#1972 Fixed compiler warnings and removed deprecated class RasterRendererApplet [CI and build,core]  
(17:55) &lt;log-bot&gt;deegree3#1972  tfr42 wants to merge 6 commits (21 files) from lat-lon:fix/compilerWarnings-1939  
(17:55) &lt;log-bot&gt;deegree3#1972  build success at 2026-07-30 18:24 see https://buildserver.deegree.org/job/pull-request/job/PR-1972/1/display/redirect  
(17:56) &lt;StephanR&gt;+1 🚀  
(17:57) &lt;copierrj&gt;+1  
(17:57) &lt;dstenger&gt;+1  
(17:58) &lt;tfr42&gt;+1  
(17:58) &lt;julianzz98&gt;+1  
(17:58) &lt;copierrj&gt;merged  
(17:58) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1973  
(17:58) &lt;log-bot&gt;deegree3#1973 NOT-MERGEABLE Added section to handbook explaining the 3 different webapp variants [documentation]  
(17:58) &lt;log-bot&gt;deegree3#1973  tfr42 wants to merge 1 commits (3 files) from lat-lon:fix/documentationWebapps-1957  
(17:58) &lt;log-bot&gt;deegree3#1973  build success at 2026-08-04 20:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1973/1/display/redirect  
(18:00) &lt;dstenger&gt;+1  
(18:00) &lt;copierrj&gt;+1  
(18:00) &lt;StephanR&gt;+1  
(18:00) &lt;tfr42&gt;+1  
(18:00) &lt;julianzz98&gt;+1  
(18:00) &lt;copierrj&gt;merged  
(18:02) &lt;tfr42&gt;I do propose to publish a new bug fix release 3.6.11  
(18:02) &lt;dstenger&gt;+1  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;julianzz98&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:03) &lt;tfr42&gt;Ok, great. I will push the button...  
(18:03) &lt;tfr42&gt;When to meet next?  
(18:04) &lt;tfr42&gt;in 2 weeks  
(18:04) &lt;copierrj&gt;19th of august  
(18:04) &lt;copierrj&gt;17:00h-18:00h CET  
(18:04) &lt;StephanR&gt;-1 not available  
(18:04) &lt;dstenger&gt;+1  
(18:04) &lt;tfr42&gt;+1  
(18:04) &lt;julianzz98&gt;+1  
(18:06) &lt;copierrj&gt;bye  
(18:06) &lt;julianzz98&gt;bye  
(18:06) &lt;dstenger&gt;Bye  
