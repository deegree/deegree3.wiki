# Meeting Minutes 2024-04-24

(17:07) &lt;copierrj&gt;hi  
(17:07) &lt;tfr42&gt;Hi  
(17:07) &lt;StephanR&gt;Hi  
(17:07) &lt;StephanR&gt;https://meet.google.com/jia-isqq-udb  
(17:09) &lt;copierrj&gt;i've got some technical difficulties  
(17:09) &lt;copierrj&gt;headset is not connecting  
(17:09) &lt;tfr&gt;Ok  
(17:09) &lt;tfr&gt;we will start to collect the topics for today  
(17:10) &lt;tfr&gt;Chat log from last meeting  
(17:10) &lt;tfr&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240410  
(17:12) &lt;stenger&gt;deegree OGC API reference implementation -&gt; status and pull requests  
(17:13) &lt;stenger&gt;Code sprint  
(17:14) &lt;StephanR&gt;Pull requests for deegree3 / deegree-ogcapi /deegree-workspaces  
(17:15) &lt;tfr&gt;Migration of JAI - https://github.com/deegree/deegree3/issues/1628  
(17:15) &lt;log-bot_&gt;deegree3#1628 Migration of JAI to Eclipse ImageN [TMC discussion,contributions welcome,dependencies,core]  
(17:15) &lt;log-bot_&gt;deegree3#1628  tfr42 opened this issue on 2024-01-11 09:28 * updated 2024-03-15 10:24 * 2 comments  
(17:16) &lt;copierrj&gt;https://github.com/deegree/deegree3/blob/775c34fc509eefd2fd2d2619ec5d128706746be8/pom.xml#L1121-L1159  
(17:17) &lt;copierrj&gt;these dependencies are causing problems in Java 17  
(17:20) &lt;copierrj&gt;https://github.com/geosolutions-it/imageio-ext/issues/143  
(17:20) &lt;log-bot_&gt;imageio-ext#143 ImageIO ext fails to build under Java 10  
(17:20) &lt;log-bot_&gt;imageio-ext#143  aaime opened this issue on 2017-10-07 10:12 * updated 2018-08-08 07:36 * 2 comments  
(17:32) &lt;tfr&gt;Let's collect all information about the behaviour under Java 17 with the different drivers and the related image formats  
(17:33) &lt;tfr&gt;Any other topic to discuss?  
(17:33) &lt;tfr&gt;If not, the let's start with Code Sprint  
(17:34) &lt;tfr&gt;Please enter your availability into the poll  
(17:34) &lt;tfr&gt;https://nuudel.digitalcourage.de/pCerKLM147Gijlhd  
(17:35) &lt;tfr&gt;If I shall add more dates, then please mail me  
(17:37) &lt;tfr&gt;There was no open task from last meeting  
(17:38) &lt;tfr&gt;And there is no open security issue open   
(17:39) &lt;tfr&gt;So, we can continue merging PR  
(17:39) &lt;copierrj&gt;(https://github.com/deegree/deegree3/issues/1681)  
(17:39) &lt;log-bot_&gt;deegree3#1681 Possible Java 17 compatibility issue regarding it.geosolutions.imageio-ext dependencies [bug]  
(17:39) &lt;log-bot_&gt;deegree3#1681  copierrj opened this issue on 2024-04-24 15:38 * updated 2024-04-24 15:38 * 0 comments  
(17:39) &lt;tfr&gt;Starting with the ones required for OGC API pull request  
(17:42) &lt;stenger&gt;https://github.com/deegree/infrastructure/pull/94  
(17:42) &lt;tfr&gt;+1  
(17:42) &lt;StephanR&gt;+1  
(17:43) &lt;julianzz98&gt;+1  
(17:43) &lt;copierrj&gt;+1  
(17:43) &lt;stenger&gt;+1  
(17:43) &lt;StephanR&gt;merged  
(17:43) &lt;stenger&gt;https://github.com/deegree/infrastructure/pull/95  
(17:43) - copierrj quit (Quit: Client closed)  
(17:44) &lt;stenger&gt;+1  
(17:44) &lt;tfr&gt;+1  
(17:44) &lt;julianzz98&gt;+1  
(17:44) &lt;StephanR&gt;+1  
(17:45) - copierrj joined  
(17:45) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/95  
(17:45) &lt;copierrj&gt;+1  
(17:46) &lt;StephanR&gt;merged  
(17:46) &lt;stenger&gt;https://github.com/deegree/deegree-workspaces/pull/17  
(17:46) &lt;log-bot_&gt;deegree-workspaces#17 Configure CRS of Kitaeinrichtungen to SRID 4326  
(17:46) &lt;log-bot_&gt;deegree-workspaces#17  dstenger wants to merge 2 commits (2 files) from lat-lon:crsKita-9452  
(17:46) &lt;tfr&gt;+1  
(17:46) &lt;julianzz98&gt;+1  
(17:46) &lt;StephanR&gt;+1  
(17:46) &lt;stenger&gt;+1  
(17:47) &lt;copierrj&gt;+1  
(17:47) &lt;StephanR&gt;merged  
(17:47) &lt;stenger&gt;https://github.com/deegree/deegree-workspaces/pull/18  
(17:47) &lt;log-bot_&gt;deegree-workspaces#18 Simplify abstract of Kita Einrichtungen  
(17:47) &lt;log-bot_&gt;deegree-workspaces#18  dstenger wants to merge 1 commits (1 files) from lat-lon:simplifyAbstract-9452  
(17:47) &lt;stenger&gt;https://cite.deegree.org/deegree-ogcapi-1.3/datasets/kitaeinrichtung  
(17:48) &lt;stenger&gt;+1  
(17:48) &lt;tfr&gt;+1  
(17:48) &lt;StephanR&gt;+1  
(17:48) &lt;copierrj&gt;+1  
(17:48) &lt;julianzz98&gt;+1  
(17:48) &lt;StephanR&gt;merged  
(17:49) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/115  
(17:49) &lt;log-bot_&gt;deegree-ogcapi#115 Upgrade dependencies to latests version including deegree 3.5.7 [enhancement,dependencies]  
(17:49) &lt;log-bot_&gt;deegree-ogcapi#115  tfr42 wants to merge 3 commits (1 files) from lat-lon:feature/upgradeDependencies-9567  
(17:49) &lt;log-bot_&gt;deegree-ogcapi#115  build success at 2024-04-10 21:20 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-115/2/display/redirect  
(17:50) &lt;tfr&gt;+1  
(17:50) &lt;StephanR&gt;+1  
(17:51) &lt;copierrj&gt;+1  
(17:53) &lt;stenger&gt;+1  
(17:54) &lt;StephanR&gt;merged  
(17:58) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1680  
(17:58) &lt;log-bot_&gt;deegree3#1680 Upgraded PostGIS JDBC driver to v2023.1.0 with support for Java 9+ [enhancement,dependencies]  
(17:58) &lt;log-bot_&gt;deegree3#1680  tfr42 wants to merge 1 commits (5 files) from tfr42:feature/migrateToNewPostgisJdbc  
(17:58) &lt;log-bot_&gt;deegree3#1680  build success at 2024-04-21 23:31 see https://buildserver.deegree.org/job/pull-request/job/PR-1680/1/display/redirect  
(18:02) &lt;tfr&gt;+1  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;julianzz98&gt;+1  
(18:02) &lt;stenger&gt;+1  
(18:02) &lt;StephanR&gt;merged  
(18:03) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1677  
(18:03) &lt;log-bot_&gt;deegree3#1677 Enhanced documention with examples how to configure different connection pool provider [enhancement,documentation]  
(18:03) &lt;log-bot_&gt;deegree3#1677  tfr42 wants to merge 3 commits (2 files) from lat-lon:improveDocForDBCP  
(18:03) &lt;log-bot_&gt;deegree3#1677  build success at 2024-04-24 11:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1677/3/display/redirect  
(18:04) &lt;copierrj&gt;+1  
(18:04) &lt;tfr&gt;+1  
(18:04) &lt;stenger&gt;+1  
(18:05) &lt;StephanR&gt;+1  
(18:05) &lt;julianzz98&gt;+1  
(18:05) &lt;StephanR&gt;merged  
(18:07) &lt;julianzz98&gt;Need to go, bye!  
(18:08) &lt;tfr&gt;Ok, then finaly  
(18:08) &lt;tfr&gt;Next Meeting  
(18:10) &lt;tfr&gt;8th of May, 1700-1800 CEST  
(18:10) &lt;copierrj&gt;+1  
(18:10) &lt;stenger&gt;0  
(18:10) &lt;StephanR&gt;+1  
(18:10) &lt;tfr&gt;+1  
(18:11) &lt;copierrj&gt;bye  
(18:11) &lt;tfr&gt;bye  