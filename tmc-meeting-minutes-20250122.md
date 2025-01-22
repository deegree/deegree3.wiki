# Meeting Minutes 2025-01-22

(17:02) &lt;tfr42&gt;Hi  
(17:02) &lt;dstenger&gt;Hi  
(17:03) &lt;StephanR&gt;Hi  
(17:03) &lt;julianzz98&gt;https://meet.google.com/ggu-ndga-uvn  
(17:03) &lt;julianzz98&gt;does the link work?  
(17:04) &lt;julianzz98&gt;didnt find a share button  
(17:04) &lt;tfr42&gt;Hello and welcome to our TMC meeting  
(17:05) &lt;tfr42&gt;Chat log of last meeting is available here:  
(17:05) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250108  
(17:06) &lt;tfr42&gt;Any open tasks from last meeting?  
(17:08) &lt;tfr42&gt;Status of releases for deegree webservices and ogcapi  
(17:08) &lt;tfr42&gt;Broken rel.ver. 3.5.9  
(17:08) &lt;tfr42&gt;issue https://github.com/deegree/deegree3/issues/1772  
(17:08) &lt;log-bot_&gt;deegree3#1772 Java Web Archive of release 3.5.9 won't deploy since included PrimeFaces and JSF versions are not compatible [bug]  
(17:08) &lt;log-bot_&gt;deegree3#1772  gdmhrogut opened this issue on 2025-01-10 11:38 * updated 2025-01-17 10:59 * 3 comments  
(17:11) &lt;tfr42&gt;Any other topic?  
(17:11) &lt;tfr42&gt;Besides PR?  
(17:12) &lt;tfr42&gt;New issue https://github.com/deegree/deegree3/issues/1771 and https://github.com/deegree/deegree3/pull/1773  
(17:12) &lt;log-bot_&gt;deegree3#1773 Fix external URL of soapwms schema [bug,WMS]  
(17:12) &lt;log-bot_&gt;deegree3#1773  florianesser wants to merge 1 commits (1 files) from florianesser:fix/soapwms-xsd-location  
(17:12) &lt;log-bot_&gt;deegree3#1773  build success at 2025-01-10 14:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1773/1/display/redirect  
(17:12) &lt;log-bot_&gt;deegree3#1771 External URL of `soapwms` schema does not resolve [bug,WMS]  
(17:12) &lt;log-bot_&gt;deegree3#1771  florianesser opened this issue on 2025-01-10 11:30 * updated 2025-01-14 20:30 * 0 comments  
(17:15) &lt;tfr42&gt;New contributor https://sourceforge.net/p/deegree/mailman/deegree-devel/thread/f3262bed-782f-4cfe-a6be-5a63b2bb48f9%40wetransform.to/#msg59116854  
(17:17) &lt;tfr42&gt;User asks for support about deegree and Spring Boot on mailing list:  
(17:17) &lt;tfr42&gt;https://sourceforge.net/p/deegree/mailman/deegree-users/thread/3D5E2CC3-D7E5-49B3-877C-296E958E51C3%40gmail.com/#msg58849493  
(17:17) &lt;tfr42&gt;Any thing else?  
(17:17) &lt;tfr42&gt;Let's start with the status of releases  
(17:18) &lt;tfr42&gt;deegree webservices 3.6.0-pre3 is available https://github.com/deegree/deegree3/releases/tag/deegree-3.6.0-pre3  
(17:19) &lt;tfr42&gt;I grouped the PR into sections which makes it easier to read   
(17:20) &lt;tfr42&gt;https://github.com/deegree/deegree3/releases/tag/deegree-3.6.0-pre2  
(17:22) &lt;tfr42&gt;contains a section like "Breaking changes" to indicate that something very imporant has changes  
(17:22) &lt;StephanR&gt;This structured release information for 3.6 is way easier to read, so this is a great addition. Thanks for that!  
(17:22) &lt;tfr42&gt;deegree webservices 3.5.9 was also published https://github.com/deegree/deegree3/releases/tag/deegree-3.5.9  
(17:23) &lt;tfr42&gt;but contains a bug stopping the web to initialize  
(17:23) &lt;tfr42&gt;as documented here https://github.com/deegree/deegree3/issues/1772  
(17:23) &lt;tfr42&gt;PR is available and was already merged  
(17:24) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1775  
(17:24) &lt;log-bot_&gt;deegree3#1775 CLOSED NOT-MERGEABLE Upgraded dependencies to latest bugfix versions [dependencies]  
(17:24) &lt;log-bot_&gt;deegree3#1775  tfr42 wants to merge 3 commits (6 files) from lat-lon:fix/upgradePostgisToFixCVE  
(17:24) &lt;log-bot_&gt;deegree3#1775  build success at 2025-01-14 22:15 see https://buildserver.deegree.org/job/pull-request/job/PR-1775/1/display/redirect  
(17:24) &lt;tfr42&gt;deegree werbservices 3.5.10-SNAPSHOT has been tested successfully tested  
(17:24) &lt;tfr42&gt;So we are back on track  
(17:26) &lt;tfr42&gt;and can release 3.5.10 to fix this issue  
(17:26) &lt;julianzz98&gt;great!  
(17:27) &lt;tfr42&gt;your vote to release 3.5.10 with PR https://github.com/deegree/deegree3/pull/1775  
(17:27) &lt;tfr42&gt;+1  
(17:27) &lt;StephanR&gt;+1  
(17:27) &lt;julianzz98&gt;+1  
(17:27) &lt;dstenger&gt;+1  
(17:28) &lt;tfr42&gt;Ok, thanks.  
(17:28) &lt;tfr42&gt;I will run the release job later.  
(17:28) &lt;tfr42&gt;And finally we have   
(17:28) &lt;tfr42&gt;deegree ogcapi 1.3.3 available: https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-1.3.3  
(17:29) &lt;tfr42&gt;Next release version is 1.3.4 planned   
(17:31) &lt;tfr42&gt;Ok, then let's continue with open PR  
(17:31) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1773   
(17:31) &lt;log-bot_&gt;deegree3#1773 Fix external URL of soapwms schema [bug,WMS]  
(17:31) &lt;log-bot_&gt;deegree3#1773  florianesser wants to merge 1 commits (1 files) from florianesser:fix/soapwms-xsd-location  
(17:31) &lt;log-bot_&gt;deegree3#1773  build success at 2025-01-10 14:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1773/1/display/redirect  
(17:32) &lt;tfr42&gt;Florian is a new contributor to the deegree project. He has accepted to respect the contribution guidelines.  
(17:32) &lt;tfr42&gt;https://sourceforge.net/p/deegree/mailman/deegree-devel/thread/f3262bed-782f-4cfe-a6be-5a63b2bb48f9%40wetransform.to/#msg59116854  
(17:32) &lt;StephanR&gt;The xsd is currently in the source tree under test resources see https://github.com/deegree/deegree3/blob/main/deegree-services/deegree-services-wms/src/test/resources/org/deegree/services/wms/controller/capabilities/soapwms.xsd  
(17:38) &lt;StephanR&gt;Would this be better ?  
(17:38) &lt;StephanR&gt;https://schemas.deegree.org/core/3.5/services/wms/  
(17:44) &lt;dstenger&gt;https://portal.ogc.org/files/?artifact_id=9541  
(17:47) &lt;StephanR&gt;regarding 3.6 release, we have this issue https://github.com/deegree/deegree3/issues/1464  
(17:47) &lt;log-bot_&gt;deegree3#1464 Preparing next release version (deegree web services 3.6) [needs discussion,TMC discussion]  
(17:47) &lt;log-bot_&gt;deegree3#1464  tfr42 opened this issue on 2023-02-01 17:35 * updated 2024-06-11 11:28 * 11 comments  
(17:59) &lt;StephanR&gt;or https://schemas.deegree.org/core/3.5/services/wms/extension/soapwms.xsd  
(17:59) &lt;tfr42&gt;+1  
(17:59) &lt;dstenger&gt;+1  
(17:59) &lt;StephanR&gt;+1  
(18:00) &lt;julianzz98&gt;+1  
(18:00) &lt;julianzz98&gt;https://schemas.deegree.org/core/3.5/services/wms/extensions/soapwms.xsd  
(18:01) &lt;dstenger&gt;+1  
(18:01) &lt;StephanR&gt;+1  
(18:01) &lt;julianzz98&gt;+1  
(18:01) &lt;tfr42&gt;+1 - I would prefer the one with   
(18:02) &lt;tfr42&gt;extensions  
(18:02) &lt;julianzz98&gt;then lets do that!  
(18:04) &lt;StephanR&gt;created an issue for that topic https://github.com/deegree/deegree3/issues/1777  
(18:04) &lt;log-bot_&gt;deegree3#1777 Move SOAPWMS schema extension to correct location to allow automated distribution  
(18:04) &lt;log-bot_&gt;deegree3#1777  stephanr opened this issue on 2025-01-22 17:04 * updated 2025-01-22 17:04 * 0 comments  
(18:05) &lt;StephanR&gt;https://meet.google.com/gij-jonn-wib  
(18:08) &lt;StephanR&gt;Votes for https://github.com/deegree/deegree3/pull/1773  
(18:08) &lt;log-bot_&gt;deegree3#1773 Fix external URL of soapwms schema [bug,WMS]  
(18:08) &lt;log-bot_&gt;deegree3#1773  florianesser wants to merge 1 commits (1 files) from florianesser:fix/soapwms-xsd-location  
(18:08) &lt;log-bot_&gt;deegree3#1773  build success at 2025-01-10 14:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1773/1/display/redirect  
(18:08) &lt;dstenger&gt;+1  
(18:08) &lt;StephanR&gt;+1  
(18:08) &lt;tfr42&gt;+1  
(18:08) &lt;julianzz98&gt;+1  
(18:08) &lt;StephanR&gt;merged  
(18:10) &lt;StephanR&gt;https://github.com/search?q=repo%3Adeegree%2Fdeegree3%20extensions%2Fservices%2Fwms%2F1.3.0&type=code  
(18:12) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/608  
(18:12) &lt;log-bot_&gt;deegree3#608 CLOSED Push new XSD files to schemas.deegree.org [website]  
(18:12) &lt;log-bot_&gt;deegree3#608  tfr42 opened this issue on 2015-10-01 09:57 * updated 2017-10-10 05:48 * 3 comments  
(18:13) &lt;tfr42&gt;Last topic for today.  
(18:14) &lt;tfr42&gt;Any ideas or hints for the user  asking about deegree with Spring Boot 3 in https://sourceforge.net/p/deegree/mailman/deegree-users/thread/3D5E2CC3-D7E5-49B3-877C-296E958E51C3%40gmail.com/#msg58849493  
(18:15) &lt;julianzz98&gt;Not from my side, sorry  
(18:20) &lt;tfr42&gt;Ok, I will ask him if he could provide a fully running code example.  
(18:20) &lt;tfr42&gt;Well, that's it for today  
(18:20) &lt;tfr42&gt;Next TMC meeting in 2 weeks?  
(18:20) - dstenger quit (Ping timeout: 240 seconds)  
(18:20) &lt;tfr42&gt;2025-02-05 1700-1800 CEt  
(18:20) &lt;tfr42&gt;+1  
(18:21) &lt;StephanR&gt;+1  
(18:21) &lt;julianzz98&gt;+1  
(18:21) &lt;julianzz98&gt;Dirk also gave a +1  
(18:22) &lt;tfr42&gt;Thank you.  
(18:22) &lt;tfr42&gt;Bye bye  
(18:22) &lt;julianzz98&gt;Bye! Until in 2 weeks!  
