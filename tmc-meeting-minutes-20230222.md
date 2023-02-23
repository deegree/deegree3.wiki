# TMC Meeting Minutes 2023-02-22

(18:34) &lt;tfr42&gt;Hi  
(18:36) &lt;StephanR&gt;Hi  
(18:36) - stenger joined  
(18:36) &lt;stenger&gt;Hi  
(18:36) &lt;StephanR&gt;Hi  
(18:37) &lt;StephanR&gt;https://meet.google.com/ibx-vkjh-npc  
(18:39) - julianzz[m] joined  
(18:39) &lt;StephanR&gt;https://meet.google.com/ibx-vkjh-npc  
(18:40) &lt;julianzz[m]&gt;Hello  
(18:40) &lt;StephanR&gt;Hi  
(18:41) &lt;tfr42&gt;Hi  
(18:42) &lt;tfr42&gt;Ok, sorry for the delay.  
(18:42) &lt;tfr42&gt;Today a little bit later as planned.  
(18:43) &lt;tfr42&gt;What is on our agenda for today?  
(18:44) &lt;stenger&gt;New deegree-ogcapi issues  
(18:44) &lt;tfr42&gt;Code Sprint and OSGeo Budget  
(18:45) &lt;stenger&gt;PRs for deegree v3.5  
(18:46) &lt;stenger&gt;FOSS4G in Prizren  
(18:47) &lt;tfr42&gt;User meeting at FOSSGIS 2023 in Berlin   
(18:47) &lt;tfr42&gt;Any open issues from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230208  
(18:49) - log-bot joined  
(18:50) &lt;tfr42&gt;Any updates on planned release version 3.6 - issue https://github.com/deegree/deegree3/issues/1464  
(18:50) &lt;log-bot&gt;deegree3#1464 Preparing next release version (deegree web services 3.6) [needs discussion,TMC discussion]  
(18:50) &lt;log-bot&gt;deegree3#1464  tfr42 opened this issue on 2023-02-01 17:35 * updated 2023-02-01 17:38 * 0 comments  
(18:50) &lt;tfr42&gt;Ok, that should be enough for today  
(18:52) &lt;tfr42&gt;Shall we start with the conferences in 2023  
(18:52) &lt;tfr42&gt;First FOSSGIS 2023 in Berlin  
(18:53) &lt;tfr42&gt;User Meeting is scheduled for 16.3. 11-12 CET https://pretalx.com/fossgis2023/talk/UCRZQC/  
(18:55) &lt;stenger&gt;https://fossgis-konferenz.de/2023/  
(18:56) &lt;tfr42&gt;TMC members will be present  
(18:56) &lt;tfr42&gt;I will send a reminder to the mailing list  
(19:01) &lt;tfr42&gt;Ok, then FOSS4G 2023 in  Prizren  
(19:01) &lt;stenger&gt;https://2023.foss4g.org/  
(19:02) &lt;tfr42&gt;We have submitted a talk about deegree current status  
(19:03) &lt;stenger&gt;https://talks.osgeo.org/foss4g-2023/talk/review/ZBCWWJS9KEMYYDKD3D33CLAVPKSLXWJ8  
(19:05) &lt;tfr42&gt;If the talk will be accepted we will be present at Prizren.  
(19:05) &lt;tfr42&gt;Next code sprint and OSGeo Budget 2023  
(19:05) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/deegree-budget-2023  
(19:06) &lt;tfr42&gt;https://wiki.osgeo.org/wiki/OSGeo_Budget_2023  
(19:07) &lt;tfr42&gt;https://nuudel.digitalcourage.de/sh3QpcS7ic5kMLXn  
(19:12) &lt;tfr42&gt;Anyone who is interested can join. Please fill in your availability.  
(19:18) &lt;stenger&gt;Nex steps: We contact the Linux Hotel and Unperfekthaus in Essen to check availability at the preferred dates.  
(19:19) &lt;tfr42&gt;Next topic: New deegree-ogcapi issues posted to https://github.com/deegree/deegree-ogcapi/issues  
(19:20) &lt;tfr42&gt;https://sourceforge.net/p/deegree/mailman/message/37771455/  
(19:25) &lt;tfr42&gt;Here the thread with my first answer https://sourceforge.net/p/deegree/mailman/deegree-devel/thread/a57744f5-d550-d0cd-390b-fb18b561e53a%40wetransform.to/#msg37771455  
(19:28) &lt;StephanR&gt;https://github.com/deegree/deegree-ogcapi/issues/76  
(19:28) &lt;log-bot&gt;deegree-ogcapi#76 Add OAS 3 URL with file extension [feature]  
(19:28) &lt;log-bot&gt;deegree-ogcapi#76  Kate-Lyndegaard opened this issue on 2023-02-22 14:42 * updated 2023-02-22 14:42 * 0 comments  
(19:28) &lt;StephanR&gt;I think this may be a interpreation of chapter 7.9 of the ogc api feature spec https://docs.opengeospatial.org/DRAFTS/17-069r4.html#encodings  
(19:32) &lt;stenger&gt;An API having base path https://api.example.org/v1/ must publish the OAS document at:  
(19:32) &lt;stenger&gt;https://api.example.org/v1/openapi.json  
(19:32) &lt;stenger&gt;Optionally, the same OAS document may be provided in YAML format:  
(19:32) &lt;stenger&gt;https://api.example.org/v1/openapi.yaml  
(19:54) &lt;tfr42&gt;This is my proposed answer for issue https://github.com/deegree/deegree-ogcapi/issues/74  
(19:54) &lt;log-bot&gt;deegree-ogcapi#74 Adapt returned response header to provide version information [feature]  
(19:54) &lt;log-bot&gt;deegree-ogcapi#74  Kate-Lyndegaard opened this issue on 2023-02-22 14:27 * updated 2023-02-22 14:27 * 0 comments  
(19:54) &lt;tfr42&gt;Thank you for opening that feature request. We would appreciate if this feature can be enabled by configuration. Please have a look into the issue https://github.com/deegree/deegree3/issues/1102 and the related pull request https://github.com/deegree/deegree3/pull/1442.  
(19:54) &lt;log-bot&gt;deegree3#1442 CLOSED NOT-MERGEABLE Enhanced configuration to hide version reference in header [enhancement,WFS,WMS,CSW,WCS,WMTS,schema change]  
(19:54) &lt;log-bot&gt;deegree3#1442  lgoltz wants to merge 4 commits (3 files) from lat-lon:versionReference-8654-1102  
(19:54) &lt;log-bot&gt;deegree3#1442  build success at 2022-12-22 13:13 see https://buildserver.deegree.org/job/pull-request/job/PR-1442/1/display/redirect  
(19:54) &lt;log-bot&gt;deegree3#1102 CLOSED version reference in response headers [enhancement,in progress]  
(19:54) &lt;log-bot&gt;deegree3#1102  axza opened this issue on 2020-11-27 12:05 * updated 2023-01-11 16:53 * 2 comments  
(19:56) &lt;tfr42&gt;... for a similar topic.  
(19:56) &lt;stenger&gt;+1  
(19:56) &lt;StephanR&gt;+1  
(19:57) &lt;julianzz[m]&gt;+1  
(20:09) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/issues/19  
(20:09) &lt;log-bot&gt;deegree-ogcapi#19 Schema files for deegree ogcapi are not published on server [bug,build]  
(20:09) &lt;log-bot&gt;deegree-ogcapi#19  tfr42 opened this issue on 2022-02-24 09:41 * updated 2023-02-15 09:56 * 1 comments  
(20:15) &lt;StephanR&gt;https://github.com/deegree/deegree3/search?q=javax.ws  
(20:21) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/End-of-Life-and-Support-Matrix  
(20:25) &lt;StephanR&gt;Side-Note regarding oracle compability: https://github.com/deegree/deegree3/issues/1474  
(20:25) &lt;log-bot&gt;deegree3#1474 Document Oracle 21 compability  
(20:25) &lt;log-bot&gt;deegree3#1474  stephanr opened this issue on 2023-02-22 19:25 * updated 2023-02-22 19:25 * 0 comments  
(20:43) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/issues/76#issuecomment-1440697387  
(20:43) &lt;log-bot&gt;deegree-ogcapi#76 Add OAS 3 URL with file extension [feature,contributions welcome]  
(20:43) &lt;log-bot&gt;deegree-ogcapi#76  Kate-Lyndegaard opened this issue on 2023-02-22 14:42 * updated 2023-02-22 19:42 * 1 comments  
(20:46) &lt;tfr42&gt;Ok, that it for today  
(20:46) &lt;tfr42&gt;Next TMC meeting?  
(20:47) &lt;tfr42&gt;2023-03-08 1700-1800  
(20:47) &lt;stenger&gt;+1  
(20:47) &lt;tfr42&gt;+1  
(20:48) &lt;StephanR&gt;+1  
(20:48) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1475 for the 3.6 update of oracle drivers  
(20:48) &lt;log-bot&gt;deegree3#1475 Update Oracle driver to 21 for JDK 17 support [documentation,modules]  
(20:48) &lt;log-bot&gt;deegree3#1475  stephanr opened this issue on 2023-02-22 19:47 * updated 2023-02-22 19:47 * 0 comments  
(20:49) &lt;tfr42&gt;Ok, thank you. And talk to you in 2 weeks.  
