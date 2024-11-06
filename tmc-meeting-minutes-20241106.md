# Meeting Minutes 2024-11-06

(17:10) &lt;copierrj&gt;hi  
(17:10) &lt;StephanR&gt;Hi  
(17:10) &lt;StephanR&gt;https://meet.google.com/mhk-jyny-cie  
(17:10) &lt;tfr42&gt;Welcome to out meeting....what is on our agenda for today?  
(17:10) &lt;tfr42&gt;Cat log from last meeting  
(17:11) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20241023  
(17:12) &lt;tfr42&gt;Any open tasks?  
(17:12) &lt;dstenger&gt;FOSSGIS 2025 in Münster  
(17:12) &lt;dstenger&gt;deegree3 issues  
(17:12) &lt;dstenger&gt;deegree3 pull requests  
(17:14) &lt;tfr42&gt;There is an open issue about deegree on OSGeoLive:   
(17:14) &lt;tfr42&gt;https://trac.osgeo.org/osgeolive/ticket/2494  
(17:14) &lt;tfr42&gt;and the related PR on GItHub   
(17:14) &lt;tfr42&gt;https://github.com/OSGeo/OSGeoLive/pull/407  
(17:14) &lt;log-bot_&gt;OSGeoLive#407 Upgrade deegree 3.6.0-pre2 with using WAR file in system tomcat  
(17:14) &lt;log-bot_&gt;OSGeoLive#407  sanak wants to merge 2 commits (3 files) from sanak:upgrade-deegree  
(17:16) &lt;tfr42&gt;Anything else?  
(17:16) &lt;julianzz98&gt;FOSS4G  
(17:17) - julianzz46 joined  
(17:18) &lt;tfr42&gt;Ok, let's start with the presentation at the FOSS4G 2024 in Belem in Brazil at the beginning of December  
(17:19) &lt;StephanR&gt;https://talks.osgeo.org/foss4g-2024/talk/UYAG8X/  
(17:19) &lt;julianzz46&gt;Next meeting I will try to present my key points and then we can discuss if we want to any important information  
(17:21) - julianzz98 quit (Ping timeout: 256 seconds)  
(17:22) &lt;tfr42&gt;Ok, great! Thanks  
(17:22) &lt;tfr42&gt;Then let's move on to the next topic  
(17:23) &lt;tfr42&gt;FOSSGIS 2025 in Germany, Münster  
(17:25) &lt;tfr42&gt;We have submitted a "OSGeo deegree - User meeting"  - ​https://pretalx.com/fossgis2025/talk/review/CZFNCXKZY9X8ADM77KESUJXPNMLVNWQT  
(17:26) &lt;tfr42&gt;The public review and voting for all submitted talks will start soon...  
(17:27) &lt;tfr42&gt;Next topic - OSGeoLive  
(17:28) &lt;tfr42&gt;https://trac.osgeo.org/osgeolive/ticket/2494  
(17:28) &lt;tfr42&gt;and the corresponding PR: https://github.com/OSGeo/OSGeoLive/pull/407  
(17:29) &lt;julianzz46&gt;I will try to help them and update the documentation accordingly  
(17:30) &lt;tfr42&gt;The documentation for OSGeo-Live will need an update too: ​https://github.com/OSGeo/OSGeoLive-doc/blob/master/doc/quickstart/deegree_quickstart.rst ​https://github.com/OSGeo/OSGeoLive-doc/blob/master/doc/overview/deegree_overview.rst  
(17:30) &lt;tfr42&gt;Cool, thanks!  
(17:37) - copierrj quit (Quit: Client closed)  
(17:40) - copierrj joined  
(17:40) &lt;julianzz46&gt;In the context of this topic, I explained that we are already working on the documentation right now  
(17:40) &lt;julianzz46&gt;Due to users mentioning outdated functionalities  
(17:42) &lt;tfr42&gt;The website has been updated at https://www.deegree.org/about-deegree/ which now lists deegree OGC API and the 3.6 pre release  
(17:43) &lt;tfr42&gt;https://www.deegree.org/download/  
(17:44) &lt;julianzz46&gt;Would be nice if there was documentation on how to update/edit the website (internally)  
(17:45) &lt;tfr42&gt;There is a checklist for releasing deegree -   
(17:45) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/Releasing-deegree  
(17:46) &lt;StephanR&gt;Changes to the website can be prepared and contributed by providing pull requests against https://github.com/deegree/deegree.github.io  
(17:46) &lt;tfr42&gt;A general guide how to update the website is not available.  
(17:48) &lt;tfr42&gt;The https://github.com/deegree/deegree.github.io/blob/master/README.md gives at least some information about the running localy.  
(17:49) &lt;tfr42&gt;Let's continue with PR  
(17:50) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1755  
(17:50) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1755  
(17:50) &lt;log-bot_&gt;deegree3#1755 Fix URL creation when header X-Forwarded-Port and X-Forwarded-Host with port are used (3.6) [bug,ready,core]  
(17:50) &lt;log-bot_&gt;deegree3#1755  stephanr wants to merge 2 commits (2 files) from gritGmbH:bugfix/fix-xforwarded-host-handling-3.6  
(17:50) &lt;log-bot_&gt;deegree3#1755  build success at 2024-11-05 09:53 see https://buildserver.deegree.org/job/pull-request/job/PR-1755/2/display/redirect  
(17:55) &lt;copierrj&gt;+1  
(17:56) &lt;dstenger&gt;+1  
(17:57) - copierrj66 joined  
(17:57) - copierrj66 quit (Client Quit)  
(17:57) - copierrj30 joined  
(17:58) &lt;julianzz46&gt;+1  
(17:58) &lt;StephanR&gt;+1  
(17:59) &lt;tfr42&gt;+1  
(17:59) &lt;julianzz46&gt;+1  
(17:59) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1756  
(17:59) &lt;log-bot_&gt;deegree3#1756 Fix URL creation when header X-Forwarded-Port and X-Forwarded-Host with port are used (3.5) [bug,ready,core]  
(17:59) &lt;log-bot_&gt;deegree3#1756  stephanr wants to merge 2 commits (2 files) from gritGmbH:bugfix/fix-xforwarded-host-handling-3.5  
(17:59) &lt;log-bot_&gt;deegree3#1756  build success at 2024-11-05 10:04 see https://buildserver.deegree.org/job/pull-request/job/PR-1756/2/display/redirect  
(17:59) &lt;dstenger&gt;+1  
(17:59) &lt;tfr42&gt;+1  
(17:59) &lt;StephanR&gt;+1  
(18:00) - copierrj quit (Ping timeout: 256 seconds)  
(18:02) - copierrj30 quit (Client Quit)  
(18:02) - copierrj joined  
(18:02) &lt;copierrj&gt;+1  
(18:03) &lt;tfr42&gt;both PR approved  
(18:04) - julianzz98 joined  
(18:05) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1755 merged  
(18:06) &lt;copierrj&gt;1756 also merged  
(18:06) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1757  
(18:06) &lt;log-bot_&gt;deegree3#1757 NOT-MERGEABLE Fix recognization of deprecated FeatureCollections in deegree (3.5) [tools,core]  
(18:06) &lt;log-bot_&gt;deegree3#1757  lgoltz wants to merge 3 commits (17 files) from lat-lon:feature/recognitionDeprecatedTypes-3.5-10004-1752  
(18:06) &lt;julianzz98&gt;Nevermind, no time  
(18:07) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1736  
(18:07) &lt;log-bot_&gt;deegree3#1736 NOT-MERGEABLE Upgraded dependencies: jts, slf4j, extra-enforcer-rules, xmlunit-matchers [dependencies]  
(18:07) &lt;log-bot_&gt;deegree3#1736  lgoltz wants to merge 3 commits (3 files) from lat-lon:fix/upgradeDependencies-3.6-3135  
(18:07) &lt;log-bot_&gt;deegree3#1736  build success at 2024-10-09 18:34 see https://buildserver.deegree.org/job/pull-request/job/PR-1736/6/display/redirect  
(18:07) &lt;copierrj&gt;+1  
(18:07) &lt;StephanR&gt;+1  
(18:07) &lt;julianzz98&gt;+1  
(18:07) &lt;tfr42&gt;+1  
(18:08) - julianzz46 quit (Ping timeout: 256 seconds)  
(18:08) &lt;dstenger&gt;+1  
(18:08) &lt;copierrj&gt;merged  
(18:09) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1742  
(18:09) &lt;log-bot_&gt;deegree3#1742 NOT-MERGEABLE Upgraded Spring Boot to v3.3.3 [dependencies]  
(18:09) &lt;log-bot_&gt;deegree3#1742  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/upgradeSpringBoot-1464  
(18:09) &lt;log-bot_&gt;deegree3#1742  build success at 2024-10-09 18:15 see https://buildserver.deegree.org/job/pull-request/job/PR-1742/3/display/redirect  
(18:09) &lt;tfr42&gt;+1  
(18:09) &lt;StephanR&gt;+1  
(18:09) &lt;dstenger&gt;+1  
(18:10) &lt;julianzz98&gt;+1  
(18:10) &lt;copierrj&gt;+1  
(18:10) &lt;copierrj&gt;needs rebase  
(18:12) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1739  
(18:12) &lt;log-bot_&gt;deegree3#1739 Upgraded to imageio-ext to latest version 1.4.12 [dependencies]  
(18:12) &lt;log-bot_&gt;deegree3#1739  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/upgradeImageioExt-1464  
(18:12) &lt;log-bot_&gt;deegree3#1739  build success at 2024-10-09 18:06 see https://buildserver.deegree.org/job/pull-request/job/PR-1739/4/display/redirect  
(18:13) &lt;julianzz98&gt;+1  
(18:13) &lt;copierrj&gt;+1  
(18:13) &lt;tfr42&gt;+1  
(18:14) &lt;StephanR&gt;+1  
(18:14) &lt;dstenger&gt;+1  
(18:14) - dstenger quit (Quit: Client closed)  
(18:15) &lt;copierrj&gt;merged  
(18:15) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1737  
(18:15) &lt;log-bot_&gt;deegree3#1737 Added property with add-opens, add-exports JVM arguments [enhancement,CI and build]  
(18:15) &lt;log-bot_&gt;deegree3#1737  tfr42 wants to merge 1 commits (3 files) from lat-lon:fix/jvmArgsJetty-1464  
(18:15) &lt;log-bot_&gt;deegree3#1737  build success at 2024-10-09 18:25 see https://buildserver.deegree.org/job/pull-request/job/PR-1737/4/display/redirect  
(18:15) &lt;julianzz98&gt;+1  
(18:15) &lt;copierrj&gt;+1  
(18:15) &lt;tfr42&gt;+1  
(18:16) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1737  
(18:16) - dstenger joined  
(18:16) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1737  
(18:16) &lt;tfr42&gt;I do propose to create a bug fix version 3.5.9 and a new pre release 3.6.0-pre3.  
(18:16) &lt;StephanR&gt;+1  
(18:16) &lt;dstenger&gt;+1  
(18:16) &lt;copierrj&gt;merged  
(18:17) &lt;tfr42&gt;Next meeting in 2 weeks?  
(18:17) &lt;julianzz98&gt;+1  
(18:17) &lt;copierrj&gt;+`  
(18:17) &lt;copierrj&gt;+1  
(18:17) &lt;StephanR&gt;+1  
(18:18) &lt;tfr42&gt;2024-11-20 1700-1800 CET  
(18:18) &lt;StephanR&gt;+1 (for preparing some new release builds)  
(18:18) &lt;copierrj&gt;+1 for proposed releases  
(18:18) &lt;dstenger&gt;+1  
(18:18) &lt;julianzz98&gt;+1 for proposed releases  
(18:18) &lt;copierrj&gt;+1  
(18:18) &lt;StephanR&gt;+1  
(18:19) &lt;dstenger&gt;Bye  
(18:19) &lt;tfr42&gt;Thnaks you, talk to you soon  
