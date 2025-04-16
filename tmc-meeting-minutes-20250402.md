# Meeting Minutes 2025-04-02

(17:01) &lt;StephanR&gt;Hi  
(17:02) &lt;dstenger&gt;Hi  
(17:02) &lt;tfr42&gt;HI  
(17:03) &lt;StephanR&gt;https://meet.google.com/mqb-henc-mxq  
(17:10) &lt;tfr42&gt;Hi and welcome to our TMC meeting  
(17:10) &lt;tfr42&gt;chat log from last meeting  
(17:10) &lt;StephanR&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250312  
(17:11) - copierrj joined  
(17:11) &lt;copierrj&gt;hi  
(17:11) &lt;copierrj&gt;hi  
(17:11) &lt;StephanR&gt;Hi  
(17:11) &lt;StephanR&gt;https://meet.google.com/mqb-henc-mxq  
(17:12) &lt;dstenger&gt;deegree reference implementation  
(17:12) &lt;julianzz98&gt;FOSSGIS recap  
(17:12) &lt;dstenger&gt;deegree3 pull requests  
(17:13) &lt;tfr42&gt;deegree code sprint  
(17:13) &lt;copierrj&gt; https://github.com/deegree/deegree3/pull/1783  
(17:13) &lt;log-bot&gt;deegree3#1783 Change logging framework to Logback and provide autoconfiguration [enhancement,TMC discussion,dependencies,breaking,core]  
(17:13) &lt;log-bot&gt;deegree3#1783  stephanr wants to merge 8 commits (21 files) from gritGmbH:enhancement/logback-with-autoconfiguration  
(17:13) &lt;log-bot&gt;deegree3#1783  build error at 2025-03-29 10:52 see https://buildserver.deegree.org/job/pull-request/job/PR-1783/7/display/redirect  
(17:13) &lt;tfr42&gt;funding oppertunities  
(17:13) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1732  
(17:13) &lt;log-bot&gt;deegree3#1732 Enhance bbox requests without geometry property to consider all geometry properties (3.6) [enhancement,needs discussion,breaking]  
(17:13) &lt;log-bot&gt;deegree3#1732  lgoltz wants to merge 1 commits (13 files) from lat-lon:feature/multipleGeomProperties-9885-32-3.6  
(17:13) &lt;log-bot&gt;deegree3#1732  build success at 2025-03-12 20:01 see https://buildserver.deegree.org/job/pull-request/job/PR-1732/15/display/redirect  
(17:18) &lt;tfr42&gt;Slides from user meeting at FOSSGIS conference are online  
(17:19) &lt;tfr42&gt;https://pretalx.com/fossgis2025/talk/JFECYY/  
(17:19) &lt;tfr42&gt;I posted a little bit on mastodon  
(17:19) &lt;tfr42&gt;https://mastodon.social/@deegree@fosstodon.org  
(17:20) &lt;tfr42&gt;Planning and funding of next code sprint in 2025  
(17:22) &lt;tfr42&gt;I do propose to send a funding request towards the FOSSGIS e.v. (OSGeo local chapter D-A-CH)  
(17:22) &lt;dstenger&gt;+1  
(17:22) &lt;StephanR&gt;+1  
(17:22) &lt;julianzz98&gt;+1  
(17:25) &lt;copierrj&gt;+1  
(17:25) &lt;tfr42&gt;I can take on this task  
(17:27) &lt;tfr42&gt;We have approx. 400 EUR left from last year. Together with the funding request of approx. 1000 EUR that should enough.  
(17:27) &lt;julianzz98&gt;ok, thanks!  
(17:27) &lt;tfr42&gt;Of course we can still ask at the LinuxHotel if they can offer a room during the week.  
(17:31) &lt;tfr42&gt;Ok, then let's move on with next topic  
(17:31) &lt;tfr42&gt;Short status about OGC compliance  
(17:31) &lt;dstenger&gt;Let's continue with reference implementations  
(17:34) &lt;dstenger&gt;I propose to use version 1.3.4 of deegree-ogcapi and 3.6.0-pre3 of deegree3  
(17:35) - dstenger quit (Quit: Client closed)  
(17:35) - dstenger joined  
(17:36) &lt;copierrj&gt;+1  
(17:37) &lt;julianzz98&gt;+1  
(17:37) &lt;StephanR&gt;+1  
(17:37) &lt;tfr42&gt;+1  
(17:37) &lt;dstenger&gt;I will take care of the installation of those versions. Stephan offered his help. At the same time we will do updates to the infrastructure as discussed during last meeting.  
(17:38) &lt;tfr42&gt;Great!  
(17:38) &lt;tfr42&gt;Then let's continue with open Pull Requests  
(17:38) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1783  
(17:38) &lt;log-bot&gt;deegree3#1783 Change logging framework to Logback and provide autoconfiguration [enhancement,TMC discussion,dependencies,breaking,core]  
(17:38) &lt;log-bot&gt;deegree3#1783  stephanr wants to merge 8 commits (21 files) from gritGmbH:enhancement/logback-with-autoconfiguration  
(17:38) &lt;log-bot&gt;deegree3#1783  build error at 2025-03-29 10:52 see https://buildserver.deegree.org/job/pull-request/job/PR-1783/7/display/redirect  
(17:39) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1795  
(17:39) &lt;log-bot&gt;deegree3#1795 Fixed error when resolving CityGML schema and its parts (3.6) [bug,CI and build,core]  
(17:39) &lt;log-bot&gt;deegree3#1795  tfr42 wants to merge 1 commits (1 files) from tfr42:fix/oasisschema  
(17:39) &lt;log-bot&gt;deegree3#1795  build success at 2025-03-29 16:06 see https://buildserver.deegree.org/job/pull-request/job/PR-1795/1/display/redirect  
(17:39) &lt;tfr42&gt;Before we look into this we should resolve the build error  
(17:40) &lt;julianzz98&gt;ok  
(17:40) - julianzz98 quit (Quit: Client closed)  
(17:42) - julianzz98 joined  
(17:44) &lt;dstenger&gt;+1  
(17:44) &lt;copierrj&gt;+1  
(17:44) &lt;StephanR&gt;+1  
(17:45) &lt;julianzz98&gt;+1  
(17:45) &lt;tfr42&gt;+1  
(17:45) &lt;copierrj&gt;emrged  
(17:45) &lt;copierrj&gt;merged  
(17:45) &lt;tfr42&gt;backport for 3.5   
(17:45) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1797  
(17:45) &lt;log-bot&gt;deegree3#1797 Fixed error when resolving CityGML schema and its parts (3.5) [bug,CI and build,core]  
(17:45) &lt;log-bot&gt;deegree3#1797  tfr42 wants to merge 1 commits (1 files) from tfr42:fix/oasisschema-3.5  
(17:45) &lt;log-bot&gt;deegree3#1797  build success at 2025-03-30 20:01 see https://buildserver.deegree.org/job/pull-request/job/PR-1797/1/display/redirect  
(17:45) &lt;tfr42&gt;+1  
(17:45) &lt;StephanR&gt;+1  
(17:45) &lt;dstenger&gt;+1  
(17:45) &lt;copierrj&gt;+1  
(17:46) &lt;copierrj&gt;merged  
(17:48) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1783#issuecomment-2772924455  
(17:53) &lt;tfr42&gt;let's postpone it for a second or more until the build job is completed  
(17:54) &lt;tfr42&gt;In the meanwhile we can talk about opne PR which are not affected by the failing unit tests  
(17:54) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1798  
(17:54) &lt;log-bot&gt;deegree3#1798 Split pipeline step for release prepare and release perform (3.6) [CI and build]  
(17:54) &lt;log-bot&gt;deegree3#1798  tfr42 wants to merge 1 commits (1 files) from tfr42:fix/releaseBuild-76-3.6  
(17:54) &lt;log-bot&gt;deegree3#1798  build error at 2025-04-02 15:49 see https://buildserver.deegree.org/job/pull-request/job/PR-1798/2/display/redirect  
(17:54) &lt;tfr42&gt;and backport for 3.5   
(17:54) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1794  
(17:54) &lt;log-bot&gt;deegree3#1794 Split pipeline step for release prepare and release perform (3.5) [CI and build]  
(17:54) &lt;log-bot&gt;deegree3#1794  tfr42 wants to merge 1 commits (1 files) from tfr42:fix/releaseBuild-76  
(17:54) &lt;log-bot&gt;deegree3#1794  build error at 2025-04-02 15:49 see https://buildserver.deegree.org/job/pull-request/job/PR-1794/2/display/redirect  
(17:55) &lt;copierrj&gt;+1  
(17:55) &lt;julianzz98&gt;+1  
(17:56) &lt;StephanR&gt;+1 (for both pr)  
(17:56) &lt;dstenger&gt;+1  
(17:56) &lt;tfr42&gt;+1  
(17:56) &lt;tfr42&gt;These PR apply the same changes on the jenkins pipeline for main and 3.5-main as applied for deegree-ogcapi repo.  
(17:56) &lt;copierrj&gt;+1  
(17:57) &lt;copierrj&gt;both merged  
(17:57) &lt;tfr42&gt;thnaks  
(17:57) &lt;StephanR&gt;Great  
(17:57) &lt;tfr42&gt;same topic but different environment  
(17:57) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1776  
(17:57) &lt;log-bot&gt;deegree3#1776 Fixed ghaction to use java version 17 for main branch [CI and build]  
(17:57) &lt;log-bot&gt;deegree3#1776  tfr42 wants to merge 1 commits (1 files) from deegree:fix/ghaction_java17  
(17:57) &lt;log-bot&gt;deegree3#1776  build success at 2025-01-06 23:57 see https://buildserver.deegree.org/job/pull-request/job/fix%252Fghaction_java17/1/display/redirect  
(17:57) &lt;log-bot&gt;deegree3#1776  build pending at 2025-04-02 15:47 see https://buildserver.deegree.org/job/pull-request/job/PR-1776/display/redirect  
(17:58) &lt;julianzz98&gt;+1  
(17:58) &lt;copierrj&gt;+1  
(17:58) &lt;tfr42&gt;+1  
(17:58) &lt;dstenger&gt;+1  
(17:58) &lt;StephanR&gt;+1  
(17:58) &lt;copierrj&gt;merged  
(18:04) &lt;tfr42&gt;a short filler before we continue with PR  
(18:04) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1792  
(18:04) &lt;log-bot&gt;deegree3#1792 Deegree skips XLink-Attributes [question,tools]  
(18:04) &lt;log-bot&gt;deegree3#1792  4DFuchs opened this issue on 2025-03-13 16:51 * updated 2025-03-17 09:11 * 3 comments  
(18:20) &lt;copierrj&gt;Because xlink is a foundational xml vocabulary used by the WFS standard some WFS features are build using xlink (eg references between different feature types) and the deegree WFS contains code to handle those instances. Therefore the author of this tool probably excluded  all xlink attributes in the mapping generator to avoid unexpected clashes  
(18:20) &lt;copierrj&gt;between build-in functionality and mapping configuration.  
(18:20) &lt;copierrj&gt;Could you provide a xml schema snippet of the complex type you are trying a generate a mapping for?  
(18:21) &lt;julianzz98&gt;+1  
(18:21) &lt;tfr42&gt;+1  
(18:21) &lt;StephanR&gt;+1  
(18:21) &lt;dstenger&gt;+1  
(18:22) &lt;julianzz98&gt;Why was https://buildserver.deegree.org/blue/organizations/jenkins/pull-request/detail/PR-1728/15/pipeline aborted?  
(18:23) &lt;StephanR&gt;The Build was aborted to enforce the build of #1783  
(18:23) &lt;tfr42&gt;The build completed successfully   
(18:23) &lt;tfr42&gt;https://buildserver.deegree.org/view/All/job/pull-request/job/PR-1783/  
(18:25) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1783  
(18:25) &lt;log-bot&gt;deegree3#1783 Change logging framework to Logback and provide autoconfiguration [enhancement,TMC discussion,dependencies,breaking,core]  
(18:25) &lt;log-bot&gt;deegree3#1783  stephanr wants to merge 8 commits (21 files) from gritGmbH:enhancement/logback-with-autoconfiguration  
(18:25) &lt;log-bot&gt;deegree3#1783  build success at 2025-04-02 16:17 see https://buildserver.deegree.org/job/pull-request/job/PR-1783/8/display/redirect  
(18:25) &lt;dstenger&gt;+1  
(18:25) &lt;copierrj&gt;+1  
(18:25) &lt;StephanR&gt;+1  
(18:27) &lt;julianzz98&gt;+1  
(18:27) &lt;tfr42&gt;+1  
(18:29) &lt;copierrj&gt;can anybody approve the PR?  
(18:31) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/1782  
(18:31) &lt;log-bot&gt;deegree3#1782 Enhance documentation for log4j configuration [documentation,blocks release]  
(18:31) &lt;log-bot&gt;deegree3#1782  julianzz98 opened this issue on 2025-02-17 10:29 * updated 2025-02-19 16:47 * 1 comments  
(18:32) &lt;copierrj&gt;merged  
(18:34) &lt;StephanR&gt;there is a log4j 1.x to logback converter at https://logback.qos.ch/translator/  
(18:37) &lt;tfr42&gt;Ok, let's decide on building (pre)-releases  
(18:37) &lt;tfr42&gt;We have still PR which should go into 3.6 final  
(18:38) &lt;tfr42&gt;So I do prefere to build a pre release  
(18:38) &lt;julianzz98&gt;Me too +1  
(18:38) &lt;copierrj&gt;agreed  
(18:38) &lt;dstenger&gt;+1  
(18:38) &lt;StephanR&gt;seems appropriate to create another pre release  
(18:38) &lt;StephanR&gt;+1  
(18:39) &lt;tfr42&gt;Ok, then we will build a pre-release  
(18:40) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1464  
(18:40) &lt;log-bot&gt;deegree3#1464 Preparing next release version (deegree web services 3.6) [needs discussion,TMC discussion]  
(18:40) &lt;log-bot&gt;deegree3#1464  tfr42 opened this issue on 2023-02-01 17:35 * updated 2025-02-05 17:13 * 12 comments  
(18:40) &lt;dstenger&gt;There are still several PRs listed in milestone of 3.6: https://github.com/deegree/deegree3/milestone/68  
(18:42) &lt;dstenger&gt;We should talk about those PRs during next meeting: https://github.com/deegree/deegree3/pull/1726 (plus PR for 3.6) and https://github.com/deegree/deegree3/pull/1758 (plus backported)  
(18:42) &lt;log-bot&gt;deegree3#1726 Enhance SqlFeatureStoreConfigCreator to apply useRefDataProps to complex xml elements (3.5) [enhancement,tools]  
(18:42) &lt;log-bot&gt;deegree3#1726  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/ignoreXSElementDeclaration-9914  
(18:42) &lt;log-bot&gt;deegree3#1726  build pending at 2025-04-02 15:47 see https://buildserver.deegree.org/job/pull-request/job/PR-1726/display/redirect  
(18:42) &lt;log-bot&gt;deegree3#1758 NOT-MERGEABLE Fix recognization of deprecated FeatureCollections in deegree (3.6) [tests failing,CI failing,tools,core]  
(18:42) &lt;log-bot&gt;deegree3#1758  lgoltz wants to merge 3 commits (18 files) from lat-lon:feature/recognitionDeprecatedTypes-3.6-10004-1752  
(18:42) &lt;log-bot&gt;deegree3#1758  build error at 2025-04-02 15:49 see https://buildserver.deegree.org/job/pull-request/job/PR-1758/12/display/redirect  
(18:43) &lt;dstenger&gt;Those two PRs are also included in the list of milestone 3.6. So, next time, we should discuss all issues/PRs of this list.  
(18:43) &lt;tfr42&gt;Yes, we need to decide on those  
(18:45) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/1464  
(18:46) &lt;tfr42&gt;NExt meeting?  
(18:46) &lt;tfr42&gt;in two weeks?  
(18:46) &lt;julianzz98&gt;16.04.2025  
(18:46) &lt;copierrj&gt;17:00h  
(18:47) &lt;copierrj&gt;2025-04-16  
(18:47) &lt;julianzz98&gt;+1  
(18:47) &lt;tfr42&gt;+1  
(18:47) &lt;copierrj&gt;+1  
(18:47) &lt;dstenger&gt;+1  
(18:49) &lt;StephanR&gt;+1  
(18:50) &lt;tfr42&gt;Thank you and talk to you in 2 weeks  
(18:50) &lt;copierrj&gt;bye  
(18:50) &lt;tfr42&gt;bye  
(18:50) &lt;dstenger&gt;Bye  
