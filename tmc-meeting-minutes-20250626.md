# Meeting Minutes 2025-06-26

(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;dstenger&gt;Hi  
(17:01) &lt;tfr42&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/fjy-tbpj-yae  
(17:07) &lt;tfr42&gt;Hi, and welcome to our TMC meeting  
(17:07) &lt;dstenger&gt;Let's start with collecting topics for today.  
(17:08) &lt;tfr42&gt;Open tasks from last meeting  
(17:08) &lt;tfr42&gt;PR for deegree webservices 3.5/3.6  
(17:08) &lt;tfr42&gt;PR for deegree ogcapi  
(17:08) &lt;tfr42&gt;Preparing EoL notice for 3.5  
(17:09) &lt;StephanR&gt;Meeting minutes from last meeting: https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250611  
(17:10) - copierrj joined  
(17:10) &lt;copierrj&gt;hi  
(17:10) &lt;StephanR&gt;Hi  
(17:10) &lt;StephanR&gt;https://meet.google.com/fjy-tbpj-yae  
(17:13) &lt;dstenger&gt;Feedback about first tests of 3.6-RC1.  
(17:13) &lt;tfr42&gt;Let's start with the recap of last meeting  
(17:13) &lt;tfr42&gt;No left overs  
(17:14) &lt;tfr42&gt;We have prepared 3.6-RC1   
(17:14) &lt;tfr42&gt;https://github.com/deegree/deegree3/releases/tag/deegree-3.6-RC1  
(17:15) &lt;tfr42&gt;The first tests have been successful   
(17:20) &lt;tfr42&gt;Shall we create a comprehensive changelog over all PRE and RC releases?  
(17:23) &lt;tfr42&gt;The final release note shall include links to all change sets from PRE and RC release, additional the Upgrade Wiki page https://github.com/deegree/deegree3/wiki/Upgrading-deegree-webservices#from-35x-to-360  
(17:24) &lt;copierrj&gt;+1  
(17:24) &lt;StephanR&gt;+1  
(17:24) &lt;tfr42&gt;+1  
(17:25) &lt;dstenger&gt;+1  
(17:27) &lt;tfr42&gt;The list of changes of behavior shall list the changes regarding the multiple geometries introduced with RC1  
(17:34) &lt;dstenger&gt;Please note that the default behavior is the old behavior. The new behavior regarding multiple geometries can be activated via a tunable.  
(17:38) &lt;StephanR&gt;i would propose to algin https://github.com/deegree/deegree3/wiki/Upgrading-deegree-webservices with https://github.com/deegree/deegree3/wiki/End-of-Life-and-Support-Matrix and do the following changes:  
(17:39) &lt;StephanR&gt;support matrix 3.5 java only 11  
(17:41) &lt;StephanR&gt;and on the upgrading wiki page to use: Supports java 17+, Supports PostgresSQL 16+/3.4+, Oracle ..., MS-SQL ...  
(17:43) &lt;copierrj&gt;+1  
(17:44) &lt;StephanR&gt;+1  
(17:44) &lt;tfr42&gt; +1  
(17:45) &lt;tfr42&gt;Changes have been applied to both wiki pages  
(17:45) &lt;StephanR&gt;Nice  
(17:45) &lt;tfr42&gt;Shall we continue with PR?  
(17:45) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1832  
(17:45) &lt;log-bot&gt;deegree3#1832 Upgraded maven dependencies to latest bugfix version [dependencies]  
(17:45) &lt;log-bot&gt;deegree3#1832  tfr42 wants to merge 5 commits (2 files) from lat-lon:fix/upgradeDeps-1120  
(17:45) &lt;log-bot&gt;deegree3#1832  build success at 2025-06-25 14:22 see https://buildserver.deegree.org/job/pull-request/job/PR-1832/1/display/redirect  
(17:45) &lt;tfr42&gt;+1  
(17:45) &lt;StephanR&gt;+1  
(17:46) &lt;copierrj&gt;+1  
(17:46) &lt;dstenger&gt;+1  
(17:46) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1829  
(17:46) &lt;log-bot&gt;deegree3#1829 Upgraded maven dependencies and plugins to latest version [dependencies]  
(17:46) &lt;log-bot&gt;deegree3#1829  tfr42 wants to merge 6 commits (1 files) from lat-lon:fix/upgradeDepsAndPlugins-1416  
(17:46) &lt;log-bot&gt;deegree3#1829  build success at 2025-06-24 19:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1829/1/display/redirect  
(17:46) &lt;dstenger&gt;+  
(17:46) &lt;StephanR&gt;+1  
(17:46) &lt;dstenger&gt;+1  
(17:47) &lt;tfr42&gt;+1  
(17:47) &lt;copierrj&gt;both merged  
(17:47) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1828  
(17:47) &lt;log-bot&gt;deegree3#1828 Added reference in handbook how to set up database tables with GmlLoader CLI [documentation]  
(17:47) &lt;log-bot&gt;deegree3#1828  julianzz98 wants to merge 1 commits (2 files) from julianzz98:updateSetupTablesDescription-1764  
(17:47) &lt;log-bot&gt;deegree3#1828  build success at 2025-06-22 13:42 see https://buildserver.deegree.org/job/pull-request/job/PR-1828/1/display/redirect  
(17:48) &lt;tfr42&gt;+1  
(17:48) &lt;copierrj&gt;+1  
(17:48) &lt;dstenger&gt;+1  
(17:48) &lt;StephanR&gt;+1  
(17:49) &lt;copierrj&gt;merged  
(17:52) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1830  
(17:52) &lt;log-bot&gt;deegree3#1830 Allow export of multiple geometry properties in GeoJSON (3.6) [bug,WFS]  
(17:52) &lt;log-bot&gt;deegree3#1830  lgoltz wants to merge 1 commits (5 files) from lat-lon:fix/handleMultipleGeoemtriesInJsonExport-501-3.6  
(17:52) &lt;log-bot&gt;deegree3#1830  build success at 2025-06-25 13:34 see https://buildserver.deegree.org/job/pull-request/job/PR-1830/1/display/redirect  
(17:53) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1831  
(17:53) &lt;log-bot&gt;deegree3#1831 Allow export of multiple geometry properties in GeoJSON (3.5) [bug,WFS]  
(17:53) &lt;log-bot&gt;deegree3#1831  lgoltz wants to merge 1 commits (5 files) from lat-lon:fix/handleMultipleGeoemtriesInJsonExport-501  
(17:53) &lt;log-bot&gt;deegree3#1831  build success at 2025-06-25 13:44 see https://buildserver.deegree.org/job/pull-request/job/PR-1831/1/display/redirect  
(17:53) &lt;dstenger&gt;Let's vote for both PRs together.  
(17:53) &lt;tfr42&gt;+1 (for both)  
(18:04) &lt;copierrj&gt;https://github.com/deegree/deegree-ogcapi/pull/160  
(18:04) &lt;log-bot&gt;deegree-ogcapi#160 Implemented support of multiple geometries [bug,inProgress]  
(18:04) &lt;log-bot&gt;deegree-ogcapi#160  lgoltz wants to merge 1 commits (9 files) from lat-lon:feature/supportOfMultipleGeometries-501  
(18:04) &lt;log-bot&gt;deegree-ogcapi#160  build error at 2025-06-25 14:23 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-160/1/display/redirect  
(18:04) &lt;copierrj&gt;probably related  
(18:09) &lt;copierrj&gt;added comment: https://github.com/deegree/deegree3/pull/1830#issuecomment-3005346414  
(18:16) &lt;dstenger&gt;Let's skip the PRs until questions are answered.  
(18:16) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1827  
(18:16) &lt;log-bot&gt;deegree3#1827 Fix nil properties in GeoJSON (3.6) [bug,WFS]  
(18:16) &lt;log-bot&gt;deegree3#1827  lgoltz wants to merge 2 commits (3 files) from lat-lon:fix/nilPropertiesInGeoJson-512-3.6  
(18:16) &lt;log-bot&gt;deegree3#1827  build success at 2025-06-25 09:34 see https://buildserver.deegree.org/job/pull-request/job/PR-1827/2/display/redirect  
(18:16) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1826  
(18:16) &lt;log-bot&gt;deegree3#1826 Fix nil properties in GeoJSON (3.5) [bug,WFS]  
(18:16) &lt;log-bot&gt;deegree3#1826  lgoltz wants to merge 2 commits (3 files) from lat-lon:fix/nilPropertiesInGeoJson-512  
(18:16) &lt;log-bot&gt;deegree3#1826  build success at 2025-06-25 09:45 see https://buildserver.deegree.org/job/pull-request/job/PR-1826/2/display/redirect  
(18:17) &lt;dstenger&gt;Let's vote for both PRs together.  
(18:23) &lt;StephanR&gt;regarding the stuff i looked for description of xsi:nil="true" and found https://www.oreilly.com/library/view/xml-in-a/0596007647/re166.html where o'reilly compared xsi:nil="true" as to be like SQL null  
(18:25) &lt;StephanR&gt;https://datatracker.ietf.org/doc/html/rfc7946  
(18:25) &lt;StephanR&gt;in chapter 3.2: A Feature object has a member with the name "properties".  The value of the properties member is an object (any JSON object or a JSON null value).  
(18:26) &lt;copierrj&gt;maybe relevant: https://github.com/INSPIRE-MIF/gp-geojson-encodings/blob/main/spec/GeoJSON_good_practice_initiation_fiche.md  
(18:29) &lt;dstenger&gt;+1 (as this pull request fixes a confusing behavior)  
(18:29) &lt;tfr42&gt;https://github.com/INSPIRE-MIF/gp-geojson-encodings/blob/main/spec/geojson-encoding-rule.md#nilreason-information  
(18:31) &lt;copierrj&gt;+1  
(18:31) &lt;tfr42&gt;+1  
(18:32) - dstenger quit (Quit: Client closed)  
(18:32) &lt;StephanR&gt;+1 (with the addition information regarding best practices)  
(18:33) - dstenger joined  
(18:33) &lt;copierrj&gt;merged  
(18:33) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/156  
(18:33) &lt;log-bot&gt;deegree-ogcapi#156 Upgraded dependencies deegree to 3.5.13 and maven plugins [dependencies]  
(18:33) &lt;log-bot&gt;deegree-ogcapi#156  tfr42 wants to merge 3 commits (1 files) from lat-lon:fix/upgradeDeegreeDepend-3.5.13-71  
(18:33) &lt;log-bot&gt;deegree-ogcapi#156  build success at 2025-06-02 14:22 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-156/2/display/redirect  
(18:34) &lt;copierrj&gt;+1  
(18:34) &lt;tfr42&gt;+1  
(18:34) &lt;StephanR&gt;+1  
(18:34) &lt;dstenger&gt;+1  
(18:34) &lt;copierrj&gt;merged  
(18:34) &lt;tfr42&gt;Ok thanks!  
(18:34) &lt;tfr42&gt;I do propose to provide a bug fix version 3.5.14   
(18:35) &lt;tfr42&gt;and deegree ogcapi 1.3.7  
(18:35) &lt;StephanR&gt;+1  
(18:35) &lt;tfr42&gt;+1  
(18:35) &lt;copierrj&gt;+1  
(18:37) &lt;dstenger&gt;+1  
(18:37) &lt;tfr42&gt;Next TMC meeting 2025-07-09 17:00-1800 CEST  
(18:37) &lt;dstenger&gt;+1  
(18:37) &lt;StephanR&gt;+1  
(18:38) &lt;copierrj&gt;bye  
(18:38) &lt;tfr42&gt;thanks and good bye  
(18:38) &lt;StephanR&gt;bye  
