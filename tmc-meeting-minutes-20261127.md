# TMC Meeting Minutes 2026-11-27 (CodeSprint at UPH in Essen - Day 3)

(09:33) &lt;tfr42&gt; Hello and good morning  
(09:33) &lt;tfr42&gt; last day at the deegree community sprint  
(09:37) &lt;tfr42&gt; to enable the download of artifacts from external repos, needed for https://github.com/deegree/deegree3/issues/1628, the Nexus repo geo-solutions is accepting requests and is unblocked  
(09:37) &lt;log-bot&gt; deegree3#1628 Migration of JAI to Eclipse ImageN [TMC discussion,contributions welcome,funding welcome,dependencies,core]  
(09:37) &lt;log-bot&gt; deegree3#1628  tfr42 opened this issue on 2024-01-11 09:28 * updated 2026-11-25 15:42 * 5 comments  
(12:21) &lt;StephanR&gt; So to speed up local builds (and temporary disabling eforcer, adoc and bom) i added to my global maven settings:  
(12:21) &lt;StephanR&gt;     &lt;profiles&gt;  
(12:21) &lt;StephanR&gt;         &lt;profile&gt;  
(12:21) &lt;StephanR&gt;             &lt;id&gt;settings-skip-bom&lt;/id&gt;  
(12:21) &lt;StephanR&gt;             &lt;properties&gt;  
(12:21) &lt;StephanR&gt;                 &lt;cyclonedx.skip&gt;true&lt;/cyclonedx.skip&gt;  
(12:21) &lt;StephanR&gt;             &lt;/properties&gt;  
(12:21) &lt;StephanR&gt;         &lt;/profile&gt;  
(12:21) &lt;StephanR&gt;         &lt;profile&gt;  
(12:21) &lt;StephanR&gt;             &lt;id&gt;settings-skip-validators&lt;/id&gt;  
(12:21) &lt;StephanR&gt;             &lt;properties&gt;  
(12:21) &lt;StephanR&gt;                 &lt;spring-javaformat.validate.skip&gt;true&lt;/spring-javaformat.validate.skip&gt;  
(12:21) &lt;StephanR&gt;                 &lt;enforcer.skip&gt;true&lt;/enforcer.skip&gt;  
(12:21) &lt;StephanR&gt;             &lt;/properties&gt;  
(12:21) &lt;StephanR&gt;         &lt;/profile&gt;  
(12:22) &lt;StephanR&gt;         &lt;profile&gt;  
(12:22) &lt;StephanR&gt;             &lt;id&gt;settings-skip-adoc&lt;/id&gt;  
(12:22) &lt;StephanR&gt;             &lt;properties&gt;  
(12:22) &lt;StephanR&gt;                 &lt;asciidoctor.skip&gt;true&lt;/asciidoctor.skip&gt;  
(12:22) &lt;StephanR&gt;             &lt;/properties&gt;  
(12:22) &lt;StephanR&gt;         &lt;/profile&gt;  
(12:22) &lt;StephanR&gt;     &lt;/profiles&gt;  
(12:54) &lt;copierrj&gt; 👋  
(12:57) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/1986  
(12:57) &lt;log-bot&gt; deegree3#1986 NOT-MERGEABLE Upgraded to Spring Boot 4.0 [ready,dependencies]  
(12:57) &lt;log-bot&gt; deegree3#1986  tfr42 wants to merge 7 commits (23 files) from lat-lon:feature/upgradeSpringBoot-4.0  
(12:57) &lt;log-bot&gt; deegree3#1986  build success at 2026-11-26 11:13 see https://buildserver.deegree.org/job/pull-request/job/PR-1986/17/display/redirect  
(12:57) &lt;tfr42&gt; +1  
(13:00) &lt;tfr42&gt; we are waiting for CI to complete build  
(13:00) &lt;tfr42&gt; postponed  
(13:00) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2059  
(13:00) &lt;log-bot&gt; deegree3#2059 Fix CRS handling in remote WMS GetFeatureInfo requests [bug,WMS]  
(13:00) &lt;log-bot&gt; deegree3#2059  julianzz98 wants to merge 1 commits (1 files) from lat-lon:fix/transformBboxRemoteWms-19  
(13:00) &lt;log-bot&gt; deegree3#2059  build success at 2026-11-26 16:58 see https://buildserver.deegree.org/job/pull-request/job/PR-2059/1/display/redirect  
(13:04) &lt;dstenger&gt; +1  
(13:05) &lt;copierrj&gt; -+0  
(13:06) &lt;StephanR&gt; +1  
(13:06) &lt;tfr42&gt; +1 (tests would be nice)  
(13:06) &lt;lyngo&gt; +1  
(13:06) &lt;copierrj&gt; merged  
(13:07) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2063  
(13:07) &lt;log-bot&gt; deegree3#2063 Added configuration for maven remote repository filtering [CI and build]  
(13:07) &lt;log-bot&gt; deegree3#2063  tfr42 wants to merge 2 commits (3 files) from lat-lon:feature/useMavenRRF  
(13:07) &lt;log-bot&gt; deegree3#2063  build success at 2026-11-27 09:16 see https://buildserver.deegree.org/job/pull-request/job/PR-2063/5/display/redirect  
(13:08) &lt;tfr42&gt; +1  
(13:08) &lt;lyngo&gt; +1  
(13:08) &lt;copierrj&gt; +1  
(13:08) &lt;StephanR&gt; +1  
(13:08) &lt;dstenger&gt; +1  
(13:09) &lt;copierrj&gt; merged  
(13:12) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2065  
(13:12) &lt;log-bot&gt; deegree3#2065 Add additional security paragraphs [documentation]  
(13:12) &lt;log-bot&gt; deegree3#2065  copierrj wants to merge 1 commits (1 files) from IDgis:improve_security_chapter  
(13:12) &lt;log-bot&gt; deegree3#2065  build pending at 2026-11-27 11:51 see https://buildserver.deegree.org/job/pull-request/job/PR-2065/display/redirect  
(13:12) &lt;copierrj&gt; +1  
(13:12) &lt;dstenger&gt; +1  
(13:12) &lt;lyngo&gt; +1  
(13:12) &lt;StephanR&gt; +1  
(13:12) &lt;tfr42&gt; +1  
(13:12) &lt;StephanR&gt; merged  
(13:13) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2066  
(13:13) &lt;log-bot&gt; deegree3#2066 #1628 - Migration to Eclipse ImageN [dependencies]  
(13:13) &lt;log-bot&gt; deegree3#2066  dstenger wants to merge 1 commits (23 files) from lat-lon:migrationToImageN-1628  
(13:13) &lt;log-bot&gt; deegree3#2066  build pending at 2026-11-27 11:51 see https://buildserver.deegree.org/job/pull-request/job/PR-2066/display/redirect  
(13:14) &lt;dstenger&gt; postponed as build is not finished  
(13:16) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2067  
(13:16) &lt;log-bot&gt; deegree3#2067 Bump the maven-plugins group with 2 updates [dependencies,CI and build,java]  
(13:16) &lt;log-bot&gt; deegree3#2067  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/maven-plugins-03be5ddf81  
(13:16) &lt;log-bot&gt; deegree3#2067  build pending at 2026-11-27 11:52 see https://buildserver.deegree.org/job/pull-request/job/PR-2067/1/display/redirect  
(13:16) &lt;dstenger&gt; +1  
(13:16) &lt;lyngo&gt; +1  
(13:16) &lt;StephanR&gt; +1  
(13:16) &lt;copierrj&gt; +1  
(13:16) &lt;tfr42&gt; +1  
(13:16) &lt;copierrj&gt; merged  
(13:16) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2068  
(13:16) &lt;log-bot&gt; deegree3#2068 Bump org.postgresql:postgresql from 42.7.14 to 42.7.15 [dependencies,java]  
(13:16) &lt;log-bot&gt; deegree3#2068  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.postgresql-postgresql-42.7.15  
(13:16) &lt;log-bot&gt; deegree3#2068  build pending at 2026-11-27 11:52 see https://buildserver.deegree.org/job/pull-request/job/PR-2068/1/display/redirect  
(13:17) &lt;copierrj&gt; +1  
(13:17) &lt;lyngo&gt; +1  
(13:17) &lt;dstenger&gt; +1  
(13:17) &lt;tfr42&gt; +1  
(13:18) &lt;StephanR&gt; +1  
(13:18) &lt;copierrj&gt; merged  
(13:19) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2070  
(13:19) &lt;log-bot&gt; deegree3#2070 Moved OwsHttpClientMock and OwsHttpResponseMock to deegree-protocol-wmts tests [tests]  
(13:19) &lt;log-bot&gt; deegree3#2070  lgoltz wants to merge 1 commits (2 files) from lat-lon:feature/moveOwsClienMock  
(13:19) &lt;log-bot&gt; deegree3#2070  build success at 2026-11-27 12:18 see https://buildserver.deegree.org/job/pull-request/job/PR-2070/1/display/redirect  
(13:19) &lt;copierrj&gt; +1  
(13:19) &lt;StephanR&gt; +1  
(13:19) &lt;lyngo&gt; +1  
(13:19) &lt;dstenger&gt; +1  
(13:19) &lt;tfr42&gt; +1  
(13:19) &lt;copierrj&gt; merged  
(13:25) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2009  
(13:25) &lt;log-bot&gt; deegree3#2009 Added EWKB reader and writer and optional PostGISEWKB dialect to support SQL/MM Part 3 - Curves [enhancement,ready,TMC discussion,documentation,core]  
(13:25) &lt;log-bot&gt; deegree3#2009  stephanr wants to merge 12 commits (124 files) from gritGmbH:enhancement/preview-ewkb-postigs-dialect  
(13:25) &lt;log-bot&gt; deegree3#2009  build success at 2026-11-26 12:24 see https://buildserver.deegree.org/job/pull-request/job/PR-2009/10/display/redirect  
(13:32) &lt;copierrj&gt; +1  
(13:43) &lt;tfr42&gt; I do propose to build a bugfix  release from current main branch (milestone https://github.com/deegree/deegree3/milestone/104)  
(13:44) &lt;tfr42&gt; 3.6.16  
(13:44) &lt;copierrj&gt; +1  
(13:44) &lt;dstenger&gt; +1  
(13:44) &lt;StephanR&gt; +1  
(13:44) &lt;tfr42&gt; +1  
(14:54) &lt;copierrj&gt; 👋  
(14:58) &lt;StephanR&gt; 👋  
(15:17) &lt;tfr42&gt; Bugfix Release is available  
(15:17) &lt;tfr42&gt; https://github.com/deegree/deegree3/releases/tag/deegree-3.6.16  
(15:17) &lt;copierrj&gt; 🎉  
(15:17) &lt;dstenger&gt; Great  
(15:22) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2066  
(15:22) &lt;log-bot&gt; deegree3#2066 Migration to Eclipse ImageN [dependencies]  
(15:22) &lt;log-bot&gt; deegree3#2066  dstenger wants to merge 1 commits (23 files) from lat-lon:migrationToImageN-1628  
(15:22) &lt;log-bot&gt; deegree3#2066  build success at 2026-11-27 12:45 see https://buildserver.deegree.org/job/pull-request/job/PR-2066/1/display/redirect  
(15:36) &lt;copierrj&gt; +1  
(15:39) &lt;tfr42&gt; +1 (a noteworthy Change)  
(15:39) &lt;StephanR&gt; +1 (looks good; should be explicitly mentioned on the release page)  
(15:39) &lt;dstenger&gt; +1  
(15:40) &lt;copierrj&gt; merged  
(15:45) &lt;tfr42&gt; The proxy for geosolutions on our repo.deegree.org will be set to read-only  
(15:45) &lt;tfr42&gt; and all duplicates loaded into that repo will be removed, e.g. commons-cli:commons-cli  
(15:45) &lt;StephanR&gt; +1  
(15:45) &lt;copierrj&gt; +1  
(15:45) &lt;tfr42&gt; +1  
(15:45) &lt;dstenger&gt; +1  
(15:56) &lt;dstenger&gt; List of libs used by the webapp: https://github.com/deegree/deegree3/pull/2066#issuecomment-7221412980  
(15:56) &lt;log-bot&gt; deegree3#2066 CLOSED NOT-MERGEABLE Migration to Eclipse ImageN [WMS,WCS,WMTS,dependencies]  
(15:56) &lt;log-bot&gt; deegree3#2066  dstenger wants to merge 1 commits (23 files) from lat-lon:migrationToImageN-1628  
(15:56) &lt;log-bot&gt; deegree3#2066  build success at 2026-11-27 12:45 see https://buildserver.deegree.org/job/pull-request/job/PR-2066/1/display/redirect  
(16:00) &lt;StephanR&gt; Also added a comment to the referenced issue regarding tesing geotiff with wms https://github.com/deegree/deegree3/issues/1628#issuecomment-7221366003  
(16:00) &lt;log-bot&gt; deegree3#1628 CLOSED Migration of JAI to Eclipse ImageN [dependencies,core]  
(16:00) &lt;log-bot&gt; deegree3#1628  tfr42 opened this issue on 2024-01-11 09:28 * updated 2026-11-27 14:57 * 7 comments  
(16:07) &lt;copierrj&gt; [ERROR] dependency: it.geosolutions.imageio-ext:imageio-ext-tiff:jar:2.1.4 (compile)  
(16:07) &lt;copierrj&gt; [ERROR]         it.geosolutions.imageio-ext:imageio-ext-tiff:jar:2.1.4 was not found in https://repo.maven.apache.org/maven2 during a previous attempt. This failure was cached in the local repository and resolution is not reattempted until the update interval of central has elapsed or updates are forced  
(16:07) &lt;copierrj&gt; [ERROR]         prefixes: Path it/geosolutions/imageio-ext/imageio-ext-tiff/2.1.4/imageio-ext-tiff-2.1.4.jar NOT allowed from deegree-repo  
(16:08) &lt;tfr42&gt; This PR should fix the error that  
(16:08) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2072  
(16:08) &lt;log-bot&gt; deegree3#2072 Added imageio-ext to the list of entries servers by repo.deegree.org [CI and build]  
(16:08) &lt;log-bot&gt; deegree3#2072  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/mavenrrfImageIoExt  
(16:08) &lt;copierrj&gt; +1  
(16:10) &lt;StephanR&gt; +1  
(16:10) &lt;dstenger&gt; I can confirm that it is fixed for a local build  
(16:10) &lt;dstenger&gt; +1  
(16:10) &lt;tfr42&gt; +1  
(16:10) &lt;copierrj&gt; merged  
(16:23) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/1986  
(16:23) &lt;log-bot&gt; deegree3#1986 Upgraded to Spring Boot 4.0 [ready,dependencies]  
(16:23) &lt;log-bot&gt; deegree3#1986  tfr42 wants to merge 8 commits (23 files) from lat-lon:feature/upgradeSpringBoot-4.0  
(16:23) &lt;log-bot&gt; deegree3#1986  build success at 2026-11-27 14:53 see https://buildserver.deegree.org/job/pull-request/job/PR-1986/19/display/redirect  
(16:23) &lt;dstenger&gt; +1  
(16:23) &lt;tfr42&gt; +1 (was tested successfull)  
(16:24) &lt;StephanR&gt; +1  
(16:29) &lt;StephanR&gt; merged  
(16:43) &lt;tfr42&gt; Next TMC Meeting will be on Wednesday 2026-12-09 17:00 CET /UTC+1  
(16:43) &lt;dstenger&gt; +1  
(16:43) &lt;StephanR&gt; +1  
(16:43) &lt;tfr42&gt; Good bye and thank you  
