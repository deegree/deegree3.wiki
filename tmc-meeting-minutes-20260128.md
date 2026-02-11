# TMC Meeting Minutes 2026-01-28

(17:00) &lt;StephanR&gt;Hi  
(17:00) - dstenger joined  
(17:00) &lt;dstenger&gt;Hi  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/wne-jnsh-vuv  
(17:01) - julianzz98 joined  
(17:01) &lt;julianzz98&gt;hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/wne-jnsh-vuv  
(17:03) - tfr11 joined  
(17:12) - copierrj joined  
(17:12) &lt;copierrj&gt;hi  
(17:13) &lt;StephanR&gt;Hi  
(17:13) &lt;StephanR&gt;https://meet.google.com/wne-jnsh-vuv  
(17:13) &lt;tfr42&gt;Hello and welcome to deegree TMC meeting   
(17:14) &lt;tfr42&gt;the chat log from last meeting  
(17:14) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260114  
(17:14) &lt;tfr42&gt;Any open tasks from last meeting?  
(17:15) &lt;tfr42&gt;Nothing left over...  
(17:15) &lt;tfr42&gt;So we can start with new topics for today  
(17:16) &lt;tfr42&gt;Any other topic we have to discuss besides Pull requests?  
(17:17) &lt;StephanR&gt;* Update on the the github-action bot  
(17:17) &lt;tfr42&gt;Removing unused Jenkins Plugins  
(17:18) &lt;copierrj&gt;+1  
(17:18) &lt;StephanR&gt;+1  
(17:20) &lt;dstenger&gt;+1  
(17:23) &lt;tfr42&gt;Ok, the list of plugins shall be documented in the infrastructure repo  
(17:23) &lt;tfr42&gt;https://github.com/deegree/infrastructure/issues/116  
(17:23) &lt;tfr42&gt;Then, ready for PR?  
(17:24) &lt;tfr42&gt;Then let's start  
(17:24) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1913  
(17:24) &lt;log-bot&gt;deegree3#1913 Fixed empty GFI response on a FeatureType with multiple geometry columns [needs discussion,under review,WMS]  
(17:24) &lt;log-bot&gt;deegree3#1913  lgoltz wants to merge 1 commits (3 files) from lat-lon:fix/geometryColumnGfi-1106  
(17:24) &lt;log-bot&gt;deegree3#1913  build success at 2026-01-14 19:26 see https://buildserver.deegree.org/job/pull-request/job/PR-1913/2/display/redirect  
(17:25) &lt;dstenger&gt;+1  
(17:25) &lt;tfr42&gt;+1  
(17:25) &lt;julianzz98&gt;+1  
(17:26) &lt;copierrj&gt;+1  
(17:28) &lt;tfr42&gt;+1  
(17:30) &lt;StephanR&gt;+1 as this fixex the logic and a note on the release should be added as this still is an behavior change  
(17:31) &lt;copierrj&gt;merged  
(17:34) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1931  
(17:34) &lt;log-bot&gt;deegree3#1931 Fixed WMS response if remote layer cannot be retrieved [bug,WMS]  
(17:34) &lt;log-bot&gt;deegree3#1931  dstenger wants to merge 3 commits (7 files) from lat-lon:fix/exceptionHandlingRemotWms-1926  
(17:34) &lt;log-bot&gt;deegree3#1931  build success at 2026-01-27 16:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1931/1/display/redirect  
(17:35) &lt;julianzz98&gt;+1  
(17:37) &lt;dstenger&gt;+1  
(17:37) &lt;StephanR&gt;+1  
(17:37) &lt;copierrj&gt;+1  
(17:38) &lt;tfr42&gt;+1  
(17:38) &lt;copierrj&gt;merged  
(17:39) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1930  
(17:39) &lt;log-bot&gt;deegree3#1930 Bump ch.qos.logback:logback-core from 1.5.21 to 1.5.25 [dependencies,java]  
(17:39) &lt;log-bot&gt;deegree3#1930  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/ch.qos.logback-logback-core-1.5.25  
(17:39) &lt;log-bot&gt;deegree3#1930  build success at 2026-01-23 19:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1930/2/display/redirect  
(17:39) &lt;copierrj&gt;+1  
(17:39) &lt;dstenger&gt;+1  
(17:39) &lt;StephanR&gt;+1  
(17:39) &lt;tfr42&gt;+1  
(17:40) &lt;julianzz98&gt;+1  
(17:40) &lt;copierrj&gt;merged  
(17:40) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1929  
(17:40) &lt;log-bot&gt;deegree3#1929 NOT-MERGEABLE Upgraded postgresql from 42.7.8 to 42.7.9 [dependencies]  
(17:40) &lt;log-bot&gt;deegree3#1929  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/upgradePostgresql  
(17:40) &lt;log-bot&gt;deegree3#1929  build success at 2026-01-23 19:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1929/2/display/redirect  
(17:40) &lt;copierrj&gt;+1  
(17:40) &lt;dstenger&gt;+1  
(17:40) &lt;StephanR&gt;+1  
(17:40) &lt;tfr42&gt;+1  
(17:41) &lt;julianzz98&gt;+1  
(17:41) &lt;copierrj&gt;merged  
(17:42) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1914  
(17:42) &lt;log-bot&gt;deegree3#1914 Fixed size of symbols in legends if size is calculated [WMS]  
(17:42) &lt;log-bot&gt;deegree3#1914  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/lendendSymbolsIfSizeIsCalculated-93  
(17:42) &lt;log-bot&gt;deegree3#1914  build success at 2026-01-14 19:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1914/2/display/redirect  
(17:43) &lt;copierrj&gt;+1  
(17:43) &lt;dstenger&gt;+1  
(17:44) &lt;StephanR&gt;+1  
(17:44) &lt;julianzz98&gt;+1  
(17:44) &lt;tfr42&gt;+1  
(17:44) &lt;copierrj&gt;merged  
(17:44) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1928  
(17:44) &lt;log-bot&gt;deegree3#1928 Improved SchemaValidator by adding an option to disable schemas from schemaLocation [enhancement,core]  
(17:44) &lt;log-bot&gt;deegree3#1928  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/optionUseGrammarPool-XPLANBOX-4581  
(17:44) &lt;log-bot&gt;deegree3#1928  build success at 2026-01-21 18:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1928/1/display/redirect  
(17:45) &lt;copierrj&gt;+1  
(17:46) &lt;dstenger&gt;+1  
(17:46) &lt;tfr42&gt;+1  
(17:46) &lt;julianzz98&gt;+1  
(17:46) &lt;StephanR&gt;+1  
(17:47) - tfr11 quit (Ping timeout: 272 seconds)  
(17:47) &lt;copierrj&gt;merged  
(17:49) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1918  
(17:49) &lt;log-bot&gt;deegree3#1918 Fixed XMLParsingException in case of empty XML elements [bug]  
(17:49) &lt;log-bot&gt;deegree3#1918  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/handleEmptyOrNullValues-XPLANBOX-4432  
(17:49) &lt;log-bot&gt;deegree3#1918  build success at 2026-01-14 19:14 see https://buildserver.deegree.org/job/pull-request/job/PR-1918/2/display/redirect  
(17:50) &lt;tfr42&gt;+1  
(17:50) &lt;copierrj&gt;+1  
(17:50) &lt;julianzz98&gt;+1  
(17:52) - copierrj quit (Quit: Client closed)  
(17:52) - copierrj joined  
(17:53) &lt;dstenger&gt;+1  
(17:54) &lt;StephanR&gt;+1  
(17:54) &lt;copierrj&gt;merged  
(17:57) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1920  
(17:57) &lt;log-bot&gt;deegree3#1920 Removed unnecessary XML APIs from dependencies [dependencies,core]  
(17:57) &lt;log-bot&gt;deegree3#1920  tfr42 wants to merge 1 commits (2 files) from lat-lon:fix/removeXmlApis-1917  
(17:57) &lt;log-bot&gt;deegree3#1920  build success at 2026-01-14 19:04 see https://buildserver.deegree.org/job/pull-request/job/PR-1920/3/display/redirect  
(17:58) &lt;dstenger&gt;+1  
(17:58) &lt;copierrj&gt;+1  
(17:59) &lt;julianzz98&gt;+0  
(17:59) &lt;tfr42&gt;+1  
(18:00) &lt;StephanR&gt;+1  
(18:01) &lt;copierrj&gt;merged  
(18:01) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1921  
(18:01) &lt;log-bot&gt;deegree3#1921 NOT-MERGEABLE Upgraded Axiom to version 2.0.0 [dependencies,core]  
(18:01) &lt;log-bot&gt;deegree3#1921  tfr42 wants to merge 1 commits (3 files) from lat-lon:fix/upgradeAxiom-1884  
(18:01) &lt;log-bot&gt;deegree3#1921  build success at 2026-01-14 19:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1921/4/display/redirect  
(18:02) &lt;dstenger&gt;+1  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;copierrj&gt;🎉  
(18:03) &lt;tfr42&gt;+1  
(18:03) &lt;julianzz98&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) &lt;copierrj&gt;merged  
(18:06) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1923  
(18:06) &lt;log-bot&gt;deegree3#1923 NOT-MERGEABLE Switched dependency for JSF CDI from weld-shaded to weld-servlet-core [console,dependencies]  
(18:06) &lt;log-bot&gt;deegree3#1923  tfr42 wants to merge 1 commits (2 files) from lat-lon:fix/switchWeldToCore-1884  
(18:06) &lt;log-bot&gt;deegree3#1923  build success at 2026-01-14 18:41 see https://buildserver.deegree.org/job/pull-request/job/PR-1923/4/display/redirect  
(18:08) &lt;dstenger&gt;+1  
(18:08) &lt;tfr42&gt;+1  
(18:08) &lt;StephanR&gt;+1  
(18:09) &lt;copierrj&gt;+1  
(18:10) &lt;julianzz98&gt;+1  
(18:10) &lt;copierrj&gt;merged  
(18:11) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1925  
(18:11) &lt;log-bot&gt;deegree3#1925 NOT-MERGEABLE Improved exception if other than the currently active workspace is validated [rest-api]  
(18:11) &lt;log-bot&gt;deegree3#1925  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/exceptionIfValidateOtherWorkspace-1875  
(18:11) &lt;log-bot&gt;deegree3#1925  build success at 2026-01-19 12:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1925/1/display/redirect  
(18:11) &lt;julianzz98&gt;+1  
(18:12) &lt;copierrj&gt;+1  
(18:12) &lt;tfr42&gt;+1  
(18:12) &lt;dstenger&gt;+1+1  
(18:12) &lt;StephanR&gt;+1  
(18:13) &lt;copierrj&gt;merged  
(18:13) &lt;tfr42&gt;Ok, shall we comclude the meeting for today?  
(18:14) &lt;copierrj&gt;release?  
(18:14) &lt;dstenger&gt;+1  
(18:14) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1924  
(18:14) &lt;log-bot&gt;deegree3#1924 Improved logging in case of errors in deegree admin console [console]  
(18:14) &lt;log-bot&gt;deegree3#1924  tfr42 wants to merge 1 commits (2 files) from lat-lon:fix/improvedErrorHandlingConsole-870  
(18:14) &lt;log-bot&gt;deegree3#1924  build success at 2026-01-14 20:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1924/1/display/redirect  
(18:14) &lt;copierrj&gt;+1  
(18:14) &lt;tfr42&gt;+1  
(18:14) &lt;StephanR&gt;+1  
(18:14) &lt;julianzz98&gt;+1  
(18:15) &lt;dstenger&gt;+1  
(18:15) &lt;copierrj&gt;merged  
(18:15) &lt;copierrj&gt;release?  
(18:16) &lt;copierrj&gt;+1  
(18:16) &lt;tfr42&gt;+1  
(18:16) &lt;dstenger&gt;+1  
(18:16) &lt;StephanR&gt;+1  
(18:16) &lt;julianzz98&gt;+1  
(18:16) &lt;tfr42&gt;Ok, great  
(18:19) &lt;tfr42&gt;I will prepare 3.6.6 bugfix version...   
(18:20) &lt;StephanR&gt;Great, thanks 👍  
(18:23) &lt;tfr42&gt;Next Meeting?  
(18:24) &lt;StephanR&gt;11.02.2026 17:00-18:00 ?  
(18:24) &lt;copierrj&gt;+1  
(18:24) &lt;tfr42&gt;+1  
(18:24) &lt;StephanR&gt;+1  
(18:24) &lt;dstenger&gt;+1  
(18:24) &lt;julianzz98&gt;+1  
(18:25) &lt;copierrj&gt;bye  
(18:25) &lt;tfr42&gt;Thank yout byse  
(18:25) &lt;julianzz98&gt;bye  
(18:25) - copierrj quit (Quit: Client closed)  
(18:25) &lt;dstenger&gt;Bye  
