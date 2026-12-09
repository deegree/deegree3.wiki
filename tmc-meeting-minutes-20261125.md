# TMC Meeting Minutes 2026-11-25 (CodeSprint at UPH in Essen - Day 1)

(10:01) &lt;tfr42&gt; Hello and good morning  
(10:02) &lt;tfr42&gt; Today we start the deegree community code sprint.  
(10:16) &lt;tfr42&gt; We will post here our agenda soon  
(10:17) &lt;tfr42&gt; You can read more about the code sprint in our github wiki  
(10:17) &lt;tfr42&gt; https://github.com/deegree/deegree3/wiki/CodeSprint_20261125_UPH  
(10:27) &lt;tfr42&gt; We are preparing our task list here https://github.com/orgs/deegree/projects/10  
(10:36) &lt;dstenger&gt; nmcli -f SSID,BSSID,FREQ,CHAN,SIGNAL dev wifi list  
(10:37) &lt;dstenger&gt; B2:9C:6C:70:63:67  
(15:30) &lt;tfr42&gt; We are still collecting the work items on the board.  
(16:48) &lt;tfr42&gt; Branch https://github.com/deegree/deegree3/tree/fix_1096_2 will be removed from repo  
(16:58) &lt;dstenger&gt; https://reposilite.com/  
(17:03) &lt;tfr42&gt; Upgrading Jenkins CI to recent version and running on JDK 25  
(17:03) &lt;tfr42&gt; https://github.com/deegree/infrastructure/pull/139  
(17:04) &lt;dstenger&gt; +1  
(17:05) &lt;tfr42&gt; +1  
(17:05) &lt;lyngo&gt; +1  
(17:06) &lt;StephanR&gt; +1  
(17:09) &lt;copierrj&gt; +1  
(17:12) &lt;copierrj&gt; merged  
(17:14) &lt;StephanR&gt; restarted some warnings occoured:  
(17:14) &lt;StephanR&gt; WARNING: Supplied DOM declares a default namespace, but is not created as namespace-aware  
(17:14) &lt;StephanR&gt; WARNING o.e.j.ee9.nested.ContextHandler#setContextPath: Empty contextPath  
(17:18) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2013  
(17:18) &lt;log-bot&gt; deegree3#2013 Updated maven plugins to latest versions [CI and build]  
(17:18) &lt;log-bot&gt; deegree3#2013  tfr42 wants to merge 1 commits (2 files) from lat-lon:fix/updatePlugins-3.6.15  
(17:18) &lt;log-bot&gt; deegree3#2013  build success at 2026-11-20 14:43 see https://buildserver.deegree.org/job/pull-request/job/PR-2013/3/display/redirect  
(17:19) &lt;tfr42&gt; https://github.com/deegree/deegree3/pull/2013  
(17:20) &lt;copierrj&gt; +1  
(17:20) &lt;lyngo&gt; +1  
(17:20) &lt;dstenger&gt; +1  
(17:20) &lt;tfr42&gt; +1  
(17:20) &lt;StephanR&gt; +1  
(17:21) &lt;copierrj&gt; merged  
(17:22) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2017  
(17:22) &lt;log-bot&gt; deegree3#2017 Upgraded jetty-maven-plugin to version 12.1.15 [CI and build]  
(17:22) &lt;log-bot&gt; deegree3#2017  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/jettyplugin-12.1.15  
(17:22) &lt;log-bot&gt; deegree3#2017  build success at 2026-11-20 14:49 see https://buildserver.deegree.org/job/pull-request/job/PR-2017/2/display/redirect  
(17:22) &lt;dstenger&gt; +1  
(17:22) &lt;tfr42&gt; +1  
(17:22) &lt;lyngo&gt; +1  
(17:22) &lt;StephanR&gt; +1  
(17:23) &lt;copierrj&gt; +1  
(17:23) &lt;copierrj&gt; merged  
(17:23) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2019  
(17:23) &lt;log-bot&gt; deegree3#2019 NOT-MERGEABLE Upgraded postgis-jdbc to version 2025.1.1 [dependencies]  
(17:23) &lt;log-bot&gt; deegree3#2019  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/upgradePostgis-2025.1.1  
(17:23) &lt;log-bot&gt; deegree3#2019  build success at 2026-11-20 14:34 see https://buildserver.deegree.org/job/pull-request/job/PR-2019/2/display/redirect  
(17:24) &lt;copierrj&gt; +1  
(17:24) &lt;tfr42&gt; +1  
(17:24) &lt;lyngo&gt; +1  
(17:24) &lt;dstenger&gt; +1  
(17:25) &lt;StephanR&gt; +1  
(17:25) &lt;copierrj&gt; merged  
(17:26) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2024  
(17:26) &lt;log-bot&gt; deegree3#2024 NOT-MERGEABLE Bump batik.version from 1.19 to 1.20 [dependencies,java]  
(17:26) &lt;log-bot&gt; deegree3#2024  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/batik.version-1.20  
(17:26) &lt;log-bot&gt; deegree3#2024  build success at 2026-11-20 13:56 see https://buildserver.deegree.org/job/pull-request/job/PR-2024/2/display/redirect  
(17:26) &lt;copierrj&gt; +1  
(17:26) &lt;tfr42&gt; +1  
(17:26) &lt;lyngo&gt; +1  
(17:26) &lt;StephanR&gt; +1  
(17:27) &lt;dstenger&gt; +1  
(17:27) &lt;copierrj&gt; merged  
(17:28) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2025  
(17:28) &lt;log-bot&gt; deegree3#2025 Bump commons-codec:commons-codec from 1.22.1 to 1.23.0 [dependencies,java]  
(17:28) &lt;log-bot&gt; deegree3#2025  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/commons-codec-commons-codec-1.23.0  
(17:28) &lt;log-bot&gt; deegree3#2025  build success at 2026-11-20 13:47 see https://buildserver.deegree.org/job/pull-request/job/PR-2025/2/display/redirect  
(17:28) &lt;dstenger&gt; +1  
(17:28) &lt;copierrj&gt; +1  
(17:28) &lt;tfr42&gt; +1  
(17:28) &lt;lyngo&gt; +1  
(17:29) &lt;StephanR&gt; +1  
(17:29) &lt;copierrj&gt; merged  
(17:29) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2027  
(17:29) &lt;log-bot&gt; deegree3#2027 Bump org.apache.commons:commons-collections4 from 4.5.0 to 4.6.0 [dependencies,java]  
(17:29) &lt;log-bot&gt; deegree3#2027  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.apache.commons-commons-collections4-4.6.0  
(17:29) &lt;log-bot&gt; deegree3#2027  build success at 2026-11-20 13:38 see https://buildserver.deegree.org/job/pull-request/job/PR-2027/2/display/redirect  
(17:29) &lt;tfr42&gt; +1  
(17:30) &lt;lyngo&gt; +1  
(17:30) &lt;dstenger&gt; +1  
(17:30) &lt;copierrj&gt; +1  
(17:30) &lt;StephanR&gt; +1  
(17:30) &lt;copierrj&gt; merged  
(17:30) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2028  
(17:30) &lt;log-bot&gt; deegree3#2028 Bump org.xmlunit:xmlunit-matchers from 2.12.0 to 2.14.0 [dependencies,java]  
(17:30) &lt;log-bot&gt; deegree3#2028  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.xmlunit-xmlunit-matchers-2.14.0  
(17:30) &lt;log-bot&gt; deegree3#2028  build success at 2026-11-20 13:24 see https://buildserver.deegree.org/job/pull-request/job/PR-2028/2/display/redirect  
(17:31) &lt;dstenger&gt; +1  
(17:31) &lt;tfr42&gt; +1  
(17:31) &lt;copierrj&gt; +1  
(17:31) &lt;StephanR&gt; +1  
(17:32) &lt;lyngo&gt; +1  
(17:32) &lt;copierrj&gt; merged  
(17:33) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2032  
(17:33) &lt;log-bot&gt; deegree3#2032 Bump org.codehaus.mojo:buildnumber-maven-plugin from 3.3.1 to 3.4.0 [dependencies,CI and build,java]  
(17:33) &lt;log-bot&gt; deegree3#2032  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.codehaus.mojo-buildnumber-maven-plugin-3.4.0  
(17:33) &lt;copierrj&gt; +1  
(17:33) &lt;lyngo&gt; +1  
(17:33) &lt;tfr42&gt; +1  
(17:33) &lt;dstenger&gt; +1  
(17:34) &lt;julianzz98&gt; +1  
(17:34) &lt;StephanR&gt; +1  
(17:35) &lt;copierrj&gt; merged  
(17:35) &lt;julianzz98&gt; No one told me you were in this chat  
(17:35) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/2033  
(17:35) &lt;log-bot&gt; deegree3#2033 Improved dependabot YAML to ignore major and minor updates  [CI and build]  
(17:35) &lt;log-bot&gt; deegree3#2033  tfr42 wants to merge 1 commits (1 files) from deegree:fix/dependabot-ignoreAndGroup  
(17:35) &lt;log-bot&gt; deegree3#2033  build success at 2026-11-20 12:46 see https://buildserver.deegree.org/job/pull-request/job/PR-2033/2/display/redirect  
(17:56) &lt;StephanR&gt; +1  
(17:56) &lt;copierrj&gt; +1  
(17:56) &lt;dstenger&gt; +1  
(17:56) &lt;tfr42&gt; +1  
(17:56) &lt;julianzz98&gt; +1  
(17:57) &lt;lyngo&gt; +1  
(17:57) &lt;copierrj&gt; merged  
(18:06) &lt;lyngo&gt; https://github.com/deegree/deegree.github.io/pull/19  
(18:06) &lt;log-bot&gt; deegree.github.io#19  Remove references to Twitter/X and use Bluesky instead on the deegree website [enhancement]  
(18:06) &lt;log-bot&gt; deegree.github.io#19  julianzz98 wants to merge 1 commits (4 files) from julianzz98:updateSocialMediaChannels-1811  
(18:09) &lt;dstenger&gt; +1  
(18:09) &lt;julianzz98&gt; +1  
(18:10) &lt;tfr42&gt; +1  
(18:10) &lt;copierrj&gt; +1  
(18:12) &lt;lyngo&gt; +1  
(18:12) &lt;StephanR&gt; +1  
(18:12) &lt;copierrj&gt; merged  
(18:51) &lt;julianzz98&gt; I will be out then. Have a nice evening and see you tomorrow!  
