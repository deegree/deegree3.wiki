# TMC Meeting Minutes 2023-03-08

(17:08) &lt;tfr42&gt;https://meet.google.com/ztu-jbkv-nnu  
(17:08) &lt;tfr42&gt;Hello  
(17:09) &lt;tfr42&gt;What's on our agenda for today?  
(17:11) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230222  
(17:11) &lt;tfr42&gt;any actions from last meeting?  
(17:12) &lt;tfr42&gt;Status of code sprint planned in Q1 2023  
(17:13) &lt;stenger&gt;deegree-ogcapi issues  
(17:14) &lt;stenger&gt;pull requests  
(17:15) &lt;tfr42&gt;And OSGeo Budget 2023 linked to the code sprint  
(17:18) &lt;tfr42&gt;The survey for the code sprint is available here: https://nuudel.digitalcourage.de/sh3QpcS7ic5kMLXn  
(17:19) &lt;tfr42&gt;The LinuxHotel is offering Friday to Sunday for the selected dates!  
(17:20) &lt;tfr42&gt;We can ask at the Unperfekthaus in Essen city as an alternative.  
(17:21) - log-bot joined  
(17:23) &lt;tfr42&gt;Ok, then I will ask the Unperfekthaus for availability.  
(17:25) &lt;tfr42&gt;And I will ask for the availability from Thurdsday to Saturday at the LinuxHotel later in May.  
(17:27) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/issues/73  
(17:27) &lt;log-bot&gt;deegree-ogcapi#73 Extend API base path to include version information [feature,contributions welcome]  
(17:27) &lt;log-bot&gt;deegree-ogcapi#73  Kate-Lyndegaard opened this issue on 2023-02-22 14:23 * updated 2023-02-22 19:03 * 0 comments  
(17:29) &lt;tfr42&gt;related to the OSGeo Budget for 2023 the inquiry to the OSGeo board: https://lists.osgeo.org/pipermail/board/2023-March/013244.html  
(17:35) &lt;StephanR&gt;Regarding naming of webapps with a path see https://tomcat.apache.org/tomcat-9.0-doc/config/context.html#Naming  
(17:45) &lt;StephanR&gt;There is a proposed standard for the headers https://www.rfc-editor.org/rfc/rfc7239  
(17:52) &lt;copierrj&gt;'While we do understand the need to add a version to a public url we are not (yet) convinced that deegree should be aware of this. Wouldn't it be possible to use a reverse proxy / ingress controller to accomplish this?'  
(17:56) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/issues/75  
(17:56) &lt;log-bot&gt;deegree-ogcapi#75 Enable configuration of links in collection response document [feature,contributions welcome]  
(17:56) &lt;log-bot&gt;deegree-ogcapi#75  Kate-Lyndegaard opened this issue on 2023-02-22 14:35 * updated 2023-02-22 19:03 * 0 comments  
(18:00) &lt;tfr42&gt;Two important PR  
(18:00) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1473  
(18:00) &lt;log-bot&gt;deegree3#1473 Bump commons-fileupload from 1.4 to 1.5 [enhancement,dependencies]  
(18:00) &lt;log-bot&gt;deegree3#1473  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/commons-fileupload-commons-fileupload-1.5  
(18:00) &lt;log-bot&gt;deegree3#1473  build success at 2023-02-22 09:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1473/1/display/redirect  
(18:00) &lt;StephanR&gt;+1  
(18:00) &lt;tfr42&gt;+1  
(18:00) &lt;stenger&gt;+1  
(18:00) &lt;julianzz[m]&gt;+1  
(18:00) &lt;copierrj&gt;+1  
(18:01) &lt;copierrj&gt;merged  
(18:01) &lt;julianzz[m]&gt;https://github.com/deegree/deegree3/pull/1468  
(18:01) &lt;log-bot&gt;deegree3#1468 NOT-MERGEABLE Upgrade of PostgreSQL JDBC driver to v42.5.2 [enhancement,dependencies]  
(18:01) &lt;log-bot&gt;deegree3#1468  tfr42 wants to merge 1 commits (1 files) from lat-lon:upgradePGDriver_42.5.2  
(18:01) &lt;log-bot&gt;deegree3#1468  build success at 2023-02-08 17:59 see https://buildserver.deegree.org/job/pull-request/job/PR-1468/3/display/redirect  
(18:01) &lt;copierrj&gt;+1  
(18:01) &lt;stenger&gt;+1  
(18:01) &lt;tfr42&gt;This PR request requires also change the implementation to configure commons file upload API  
(18:01) &lt;tfr42&gt;+1  
(18:02) &lt;julianzz[m]&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;copierrj&gt;merged  
(18:02) &lt;tfr42&gt;+1  
(18:02) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1461  
(18:02) &lt;log-bot&gt;deegree3#1461 Upgrade Spring Boot to 2.5.14, Spring Batch 4.3.6 and Spring Core 5.3.20 [enhancement,dependencies]  
(18:02) &lt;log-bot&gt;deegree3#1461  tfr42 wants to merge 1 commits (1 files) from lat-lon:upgradeSpringDependencies  
(18:02) &lt;log-bot&gt;deegree3#1461  build success at 2023-02-08 18:22 see https://buildserver.deegree.org/job/pull-request/job/PR-1461/3/display/redirect  
(18:02) &lt;tfr42&gt;+1  
(18:02) &lt;copierrj&gt;+1  
(18:03) &lt;StephanR&gt;+1  
(18:03) &lt;stenger&gt;+1  
(18:03) &lt;julianzz[m]&gt;+1  
(18:03) &lt;copierrj&gt;merged  
(18:04) &lt;tfr42&gt;Ok, that's it for today  
(18:04) &lt;tfr42&gt;Next TMC Meeting?  
(18:04) &lt;copierrj&gt;22nd of March  
(18:04) &lt;julianzz[m]&gt;22.03.2023  
(18:04) &lt;copierrj&gt;17:00h-18:00h  
(18:04) &lt;copierrj&gt;CET  
(18:04) &lt;tfr42&gt;+1  
(18:04) &lt;copierrj&gt;+1  
(18:04) &lt;stenger&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) &lt;julianzz[m]&gt;+1  
(18:05) &lt;copierrj&gt;bye  
(18:05) &lt;tfr42&gt;Thank you   
(18:06) &lt;tfr42&gt;see you in Berlin at the FOSSGIS conference   
(18:07) &lt;stenger&gt;Bye  
(18:07) &lt;tfr42&gt;bye  
