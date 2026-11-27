# TMC Meeting Minutes 2026-11-27 (CodeSprint at UPH in Essen - Day 3)

(09:33) &lt;tfr42&gt; Hello and good morning  
(09:33) &lt;tfr42&gt; last day at the deegree community sprint  
(09:37) &lt;tfr42&gt; to enable the download of artifacts from external repos, needed for https://github.com/deegree/deegree3/issues/1628, the Nexus repo geo-solutions is accepting requests and is unblocked  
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
(12:57) &lt;tfr42&gt; +1  
(13:00) &lt;tfr42&gt; we are waiting for CI to complete build  
(13:00) &lt;tfr42&gt; postponed  
(13:00) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2059  
(13:04) &lt;dstenger&gt; +1  
(13:05) &lt;copierrj&gt; -+0  
(13:06) &lt;StephanR&gt; +1  
(13:06) &lt;tfr42&gt; +1 (tests would be nice)  
(13:06) &lt;lyngo&gt; +1  
(13:06) &lt;copierrj&gt; merged  
(13:07) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2063  
(13:08) &lt;tfr42&gt; +1  
(13:08) &lt;lyngo&gt; +1  
(13:08) &lt;copierrj&gt; +1  
(13:08) &lt;StephanR&gt; +1  
(13:08) &lt;dstenger&gt; +1  
(13:09) &lt;copierrj&gt; merged  
(13:12) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2065  
(13:12) &lt;copierrj&gt; +1  
(13:12) &lt;dstenger&gt; +1  
(13:12) &lt;lyngo&gt; +1  
(13:12) &lt;StephanR&gt; +1  
(13:12) &lt;tfr42&gt; +1  
(13:12) &lt;StephanR&gt; merged  
(13:13) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2066  
(13:14) &lt;dstenger&gt; postponed as build is not finished  
(13:16) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2067  
(13:16) &lt;dstenger&gt; +1  
(13:16) &lt;lyngo&gt; +1  
(13:16) &lt;StephanR&gt; +1  
(13:16) &lt;copierrj&gt; +1  
(13:16) &lt;tfr42&gt; +1  
(13:16) &lt;copierrj&gt; merged  
(13:16) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2068  
(13:17) &lt;copierrj&gt; +1  
(13:17) &lt;lyngo&gt; +1  
(13:17) &lt;dstenger&gt; +1  
(13:17) &lt;tfr42&gt; +1  
(13:18) &lt;StephanR&gt; +1  
(13:18) &lt;copierrj&gt; merged  
(13:19) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2070  
(13:19) &lt;copierrj&gt; +1  
(13:19) &lt;StephanR&gt; +1  
(13:19) &lt;lyngo&gt; +1  
(13:19) &lt;dstenger&gt; +1  
(13:19) &lt;tfr42&gt; +1  
(13:19) &lt;copierrj&gt; merged  
(13:25) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2009  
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
(16:00) &lt;StephanR&gt; Also added a comment to the referenced issue regarding tesing geotiff with wms https://github.com/deegree/deegree3/issues/1628#issuecomment-7221366003  
(16:07) &lt;copierrj&gt; [ERROR] dependency: it.geosolutions.imageio-ext:imageio-ext-tiff:jar:2.1.4 (compile)  
(16:07) &lt;copierrj&gt; [ERROR]         it.geosolutions.imageio-ext:imageio-ext-tiff:jar:2.1.4 was not found in https://repo.maven.apache.org/maven2 during a previous attempt. This failure was cached in the local repository and resolution is not reattempted until the update interval of central has elapsed or updates are forced  
(16:07) &lt;copierrj&gt; [ERROR]         prefixes: Path it/geosolutions/imageio-ext/imageio-ext-tiff/2.1.4/imageio-ext-tiff-2.1.4.jar NOT allowed from deegree-repo  
(16:08) &lt;tfr42&gt; This PR should fix the error that  
(16:08) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2072  
(16:08) &lt;copierrj&gt; +1  
(16:10) &lt;StephanR&gt; +1  
(16:10) &lt;dstenger&gt; I can confirm that it is fixed for a local build  
(16:10) &lt;dstenger&gt; +1  
(16:10) &lt;tfr42&gt; +1  
(16:10) &lt;copierrj&gt; merged  
(16:23) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/1986  
(16:23) &lt;dstenger&gt; +1  
(16:23) &lt;tfr42&gt; +1 (was tested successfull)  
(16:24) &lt;StephanR&gt; +1  
(16:29) &lt;StephanR&gt; merged  
(16:43) &lt;tfr42&gt; Next TMC Meeting will be on Wednesday 2026-12-09 17:00 CET /UTC+1  
(16:43) &lt;dstenger&gt; +1  
(16:43) &lt;StephanR&gt; +1  
(16:43) &lt;tfr42&gt; Good bye and thank you  
