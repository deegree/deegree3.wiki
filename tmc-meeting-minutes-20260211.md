# TMC Meeting Minutes 2026-02-11

(16:59) &lt;dstenger&gt;Hi  
(16:59) &lt;StephanR&gt;Hi  
(17:00) - tfr42 joined  
(17:00) &lt;StephanR&gt;https://meet.google.com/twd-zkgk-dmq  
(17:01) - julianzz98 joined  
(17:01) &lt;julianzz98&gt;Hello  
(17:02) &lt;dstenger&gt;https://meet.google.com/twd-zkgk-dmq  
(17:02) &lt;StephanR&gt;Hi  
(17:03) &lt;tfr42&gt;Hi  
(17:06) &lt;StephanR&gt;Meeting minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260128  
(17:11) &lt;tfr42&gt;Hello and welcome to our TMC meeting  
(17:11) - copierrj joined  
(17:11) &lt;tfr42&gt;Any open tasks from last meeting?  
(17:12) &lt;copierrj&gt;hi  
(17:12) &lt;StephanR&gt;Hi  
(17:12) &lt;StephanR&gt;https://meet.google.com/twd-zkgk-dmq  
(17:13) &lt;dstenger&gt;I don't think there is any open task.  
(17:15) &lt;tfr42&gt;For your information there is a discussion open in https://github.com/deegree/deegree3/discussions/1932  
(17:16) &lt;tfr42&gt;How to run deegree under TomEE  
(17:18) &lt;tfr42&gt;The issue with the GH action updating the website is resolved  
(17:18) &lt;tfr42&gt;https://github.com/deegree/infrastructure/issues/117  
(17:18) &lt;tfr42&gt;Reason is unclear  
(17:21) - copierrj quit (Quit: Client closed)  
(17:22) &lt;tfr42&gt;https://github.com/deegree/deegree.github.io/blob/master/Gemfile  
(17:23) - copierrj joined  
(17:25) &lt;tfr42&gt;Other topics beside open PR?  
(17:26) &lt;tfr42&gt;There will be a user meeting at the FOSSGIS 2026 conference in Göttingen, Germany.  
(17:27) &lt;tfr42&gt;https://pretalx.com/fossgis2026/talk/T87QKS/  
(17:27) &lt;tfr42&gt;26.03.2026 11:10–12:10, BoF1 (ZHG 001)  
(17:29) &lt;tfr42&gt;There is a community code sprint on Saturday  
(17:29) &lt;tfr42&gt;https://www.fossgis.de/wiki/Konferenz_2026/Community-Sprint  
(17:31) &lt;tfr42&gt;Then lets start with PR  
(17:32) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/192  
(17:32) &lt;log-bot&gt;deegree-ogcapi#192 Upgraded dependency deegree to 3.6.6 [dependencies]  
(17:32) &lt;log-bot&gt;deegree-ogcapi#192  julianzz98 wants to merge 1 commits (1 files) from lat-lon:fix/upgradeDeegreeDependency-1163  
(17:32) &lt;log-bot&gt;deegree-ogcapi#192  build success at 2026-01-30 17:20 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-192/1/display/redirect  
(17:32) &lt;dstenger&gt;+1  
(17:32) &lt;copierrj&gt;+1  
(17:33) &lt;tfr42&gt;+1  
(17:34) &lt;StephanR&gt;+1  
(17:34) &lt;julianzz98&gt;+1  
(17:34) &lt;copierrj&gt;merged  
(17:34) - copierrj quit (Quit: Client closed)  
(17:34) - copierrj joined  
(17:35) &lt;tfr42&gt;for deegree webservices  
(17:35) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1922  
(17:35) &lt;log-bot&gt;deegree3#1922 Upgraded jetty-maven-plugin to version 12 which supports Jakarta 10 API [CI and build]  
(17:35) &lt;log-bot&gt;deegree3#1922  tfr42 wants to merge 1 commits (10 files) from lat-lon:fix/jettyEE10Plugin-1401  
(17:35) &lt;log-bot&gt;deegree3#1922  build success at 2026-01-29 12:40 see https://buildserver.deegree.org/job/pull-request/job/PR-1922/5/display/redirect  
(17:36) &lt;tfr42&gt;+1  
(17:37) &lt;dstenger&gt;+1  
(17:37) &lt;copierrj&gt;+1  
(17:37) &lt;StephanR&gt;+1  
(17:38) &lt;julianzz98&gt;+1  
(17:38) &lt;copierrj&gt;merged  
(17:40) &lt;tfr42&gt;Let's have a look on https://github.com/deegree/deegree3/pull/816  
(17:40) &lt;log-bot&gt;deegree3#816 Fix axis order for urn:ogc:def:crs:EPSG::4269 in crs-definition (#1962) [bug,contributions welcome,stuck]  
(17:40) &lt;log-bot&gt;deegree3#816  vog wants to merge 1 commits (1 files) from m-click:bugfix/epsg4269-axis-order  
(17:40) &lt;log-bot&gt;deegree3#816  build success at 2026-01-29 13:13 see https://buildserver.deegree.org/job/pull-request/job/PR-816/182/display/redirect  
(17:42) - julianzz98 quit (Quit: Client closed)  
(17:55) - julianzz98 joined  
(17:56) &lt;tfr42&gt;We leave the PR untouched. Nothing to add here. We do appreciate the feedback by the contributor but unfortunately the changes we have requested in 2018 were not addressed. The bot will do it's work in 90 days.  
(17:56) &lt;StephanR&gt;+1  
(17:56) &lt;dstenger&gt;+1  
(17:56) &lt;julianzz98&gt;+1  
(17:56) &lt;copierrj&gt;+1  
(17:57) &lt;tfr42&gt;+1  
(17:57) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1915  
(17:57) &lt;log-bot&gt;deegree3#1915 00felix: upgrade org.apache.james:apache-mime4j-core to 0.8.10 [contributor review]  
(17:57) &lt;log-bot&gt;deegree3#1915  00felix wants to merge 8 commits (2 files) from 00felix:main  
(17:57) &lt;log-bot&gt;deegree3#1915  build success at 2026-01-29 12:48 see https://buildserver.deegree.org/job/pull-request/job/PR-1915/4/display/redirect  
(17:57) &lt;StephanR&gt;Some Background information on that i did comaparsion of the sbom at https://gist.github.com/stephanr/f661353be6fe2b6024fc886dd1e72e9c  
(18:02) &lt;copierrj&gt;issue closed with comment  
(18:06) &lt;StephanR&gt;Regarding jboss-logging i am looking at https://github.com/jboss-logging/jboss-logging  
(18:08) &lt;StephanR&gt;https://docs.jboss.org/weld/reference/latest/en-US/html/logging.html  
(18:09) &lt;StephanR&gt;From looking at the weld documentation it lookls likte it should currently default or fallback to SLF4J  
(18:11) &lt;tfr42&gt;I added issue https://github.com/deegree/deegree3/issues/1933 as a reminder  
(18:11) &lt;log-bot&gt;deegree3#1933 Check the usage of JBoss logging in deegree [TMC discussion]  
(18:11) &lt;log-bot&gt;deegree3#1933  tfr42 opened this issue on 2026-02-11 17:10 * updated 2026-02-11 17:10 * 0 comments  
(18:11) &lt;tfr42&gt;Any news on https://github.com/deegree/deegree3/issues/1837  
(18:11) &lt;log-bot&gt;deegree3#1837 Change imageio-ext dependencies back to upstream project as soon as JAXB 4.0 API is supported [contributions welcome,funding welcome,dependencies,core]  
(18:11) &lt;log-bot&gt;deegree3#1837  tfr42 opened this issue on 2025-07-03 17:32 * updated 2025-10-29 16:48 * 1 comments  
(18:23) &lt;tfr42&gt;Ok, then let's conclude the meeting  
(18:24) &lt;dstenger&gt;I propose to create a new release of deegree ogcapi webservices  
(18:25) &lt;copierrj&gt;+1  
(18:25) &lt;StephanR&gt;+1  
(18:25) &lt;tfr42&gt;+1 for ogcapi  
(18:26) &lt;dstenger&gt;Corrected name: deegree ogcapi version 2.0.3  
(18:26) &lt;dstenger&gt;+1  
(18:26) &lt;copierrj&gt;+1  
(18:26) &lt;copierrj&gt;next meeting 25th of februari?  
(18:26) &lt;StephanR&gt;+1  
(18:26) &lt;julianzz98&gt;+1  
(18:26) &lt;copierrj&gt;+1  
(18:27) &lt;tfr42&gt;-1 on vacation  
(18:27) &lt;dstenger&gt;+1  
(18:28) &lt;copierrj&gt;bye  
(18:28) &lt;tfr42&gt;bye  
(18:28) &lt;dstenger&gt;Bye  
(18:28) &lt;julianzz98&gt;bye  
