# TMC Meeting Minutes 2023-03-22

(16:56) &lt;stempler&gt;Hello  
(16:56) - Kapil77 quit (Client Quit)  
(16:56) - KapilA joined  
(16:57) &lt;StephanR&gt;Hi  
(17:00) - stenger joined  
(17:00) &lt;tfr_&gt;Hi  
(17:00) &lt;StephanR&gt;Hi  
(17:00) &lt;stenger&gt;Hi  
(17:01) - KateLyndegaard joined  
(17:01) &lt;StephanR&gt;https://meet.google.com/egx-mqhv-ciu  
(17:01) - copierrj joined  
(17:02) &lt;copierrj&gt;hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/egx-mqhv-ciu  
(17:02) &lt;tfr_&gt;Hi and welcome to our deegree TMC meeting  
(17:02) &lt;tfr_&gt;What is on our agenda for today?  
(17:04) &lt;tfr_&gt;Any open topics from last TMC meeting?  
(17:04) &lt;tfr_&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230308  
(17:05) &lt;tfr_&gt;Planned Code Sprint for deegree v3.5  
(17:06) &lt;stenger&gt;FOSS4G conference  
(17:06) &lt;tfr_&gt;Status of releasing deegree webservices 3.5  
(17:06) &lt;stenger&gt;OGC and OSGeo Code s  
(17:06) &lt;stenger&gt;Sprint  
(17:07) &lt;stempler&gt;Feedback on issue #76 "Add OAS 3 URL with file extension" and related Pull Requests would be great  
(17:07) &lt;stenger&gt;Corrected: OCG, ASF and OSGeo Code Sprint  
(17:07) &lt;stempler&gt;Similar for questions on #74 "Adapt returned response header to provide version information"  
(17:08) &lt;tfr_&gt;OK, then let's start with the organisational topics and announcements  
(17:10) &lt;tfr_&gt;FOSS4G in Prizren from 27 of June until 1st of July  
(17:10) &lt;stenger&gt;https://portal.ogc.org/public_ogc/register/230425osos_codesprint.php  
(17:11) &lt;tfr_&gt;Joint Code sprint of OGC OSGeo and ASF  
(17:12) &lt;tfr_&gt;deegree Code sprint v3.5 is planned April/May, none of our prefered dates are available at the LinuxHotel  
(17:14) &lt;tfr_&gt;We will most likely meet then at the UPH in Essen  
(17:14) &lt;tfr_&gt;How to answer the question when releasing deegree webservices 3.5   
(17:14) &lt;tfr_&gt;How to answer the question when releasing deegree webservices 3.5?  
(17:16) &lt;tfr_&gt;We plan to finalize the version 3.5 during the code sprint planned for May 2023.  
(17:17) &lt;tfr_&gt;https://github.com/deegree/deegree3/issues/1464  
(17:17) &lt;log-bot&gt;deegree3#1464 Preparing next release version (deegree web services 3.6) [needs discussion,TMC discussion]  
(17:17) &lt;log-bot&gt;deegree3#1464  tfr42 opened this issue on 2023-02-01 17:35 * updated 2023-03-17 11:19 * 1 comments  
(17:18) &lt;tfr_&gt;Open questions about PR forseen for deegree OGC API  
(17:19) &lt;tfr_&gt;https://github.com/deegree/deegree-ogcapi/issues/74  
(17:19) &lt;log-bot&gt;deegree-ogcapi#74 Adapt returned response header to provide version information [feature,contributions welcome]  
(17:19) &lt;log-bot&gt;deegree-ogcapi#74  Kate-Lyndegaard opened this issue on 2023-02-22 14:27 * updated 2023-03-14 16:54 * 2 comments  
(17:24) &lt;tfr_&gt;Example workspace for deegree OGC API: https://github.com/deegree/deegree-workspaces/tree/main/ogcapi-workspace/ogcapi  
(17:33) &lt;KateLyndegaard&gt;API-20: Include the major version number in the URI  
(17:33) &lt;KateLyndegaard&gt;The URI of an API (base path) must include the major version number, prefixed by the letter v. This allows the exploration of multiple versions of an API in the browser. The minor and patch version numbers are not part of the URI and may not have any impact on existing client implementations.  
(17:33) &lt;KateLyndegaard&gt;An example of a base path for an API with current version 1.0.2:  
(17:33) &lt;KateLyndegaard&gt;https://api.example.org/v1/  
(17:34) &lt;KateLyndegaard&gt;https://publicatie.centrumvoorstandaarden.nl/api/adr/  
(17:36) &lt;tfr_&gt;Currently http://cite.deegree.org/deegree-ogcapi-1.3/datasets/kitaeinrichtung/api responses with "version": "1.0"  
(17:39) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/main/deegree-core/deegree-core-commons/src/main/java/org/deegree/commons/utils/TunableParameter.java  
(17:39) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/main/deegree-services/deegree-webservices-handbook/src/main/asciidoc/appendix.adoc  
(17:41) &lt;stempler&gt;https://github.com/deegree/deegree-ogcapi/issues/76  
(17:41) &lt;log-bot&gt;deegree-ogcapi#76 Add OAS 3 URL with file extension [feature,contributions welcome]  
(17:41) &lt;log-bot&gt;deegree-ogcapi#76  Kate-Lyndegaard opened this issue on 2023-02-22 14:42 * updated 2023-03-16 08:56 * 3 comments  
(17:58) &lt;tfr_&gt;I do propose to create a new Dockerfile for OGC API in https://github.com/deegree/deegree-ogcapi/Dockerfile  
(17:59) &lt;stenger&gt;+1  
(18:00) &lt;StephanR&gt;+1  
(18:00) &lt;copierrj&gt;+1  
(18:00) &lt;tfr_&gt;Currently no open pull request with fixing a security vulnerability  
(18:00) &lt;tfr_&gt;So no action to take today  
(18:02) &lt;tfr_&gt;Next meeting in 2 weeks  
(18:02) &lt;StephanR&gt;2023-04-05 17:00 ?  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;stenger&gt;+1  
(18:02) - KateLyndegaard quit (Quit: Client closed)  
(18:02) &lt;tfr_&gt;+1  
(18:03) &lt;tfr_&gt;See you soon  
(18:03) &lt;tfr_&gt;https://github.com/deegree/infrastructure/pull/56  
(18:03) &lt;tfr_&gt;is upgrading Nexus to next bug fix version  
(18:03) &lt;copierrj&gt;+1  
(18:04) &lt;stenger&gt;+1  
(18:04) - KapilA quit (Quit: Client closed)  
(18:04) &lt;tfr_&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) - stempler left  
(18:04) &lt;copierrj&gt;merged  
(18:04) &lt;tfr_&gt;https://github.com/deegree/infrastructure/pull/55  
(18:05) &lt;copierrj&gt;+1  
(18:05) &lt;tfr_&gt;is upgrading Jenkins to next LTS version  
(18:06) &lt;tfr_&gt;+1+1  
(18:07) &lt;stenger&gt;+1  
(18:07) &lt;StephanR&gt;+1  
(18:08) &lt;copierrj&gt;merged  
(18:12) &lt;StephanR&gt;My proposal would be to prepare a pr regarding the routing issues on our jenkins and suggest to create a pr and include you for review  
(18:12) &lt;StephanR&gt;And in case you accept that pr i would apply it afterwards  
(18:12) &lt;copierrj&gt;+1  
(18:12) &lt;tfr_&gt;+1  
(18:13) &lt;StephanR&gt;+1  
(18:17) &lt;StephanR&gt;The containers are up now  
(18:21) &lt;tfr_&gt;Jenkins plugins have been updated and Jenkins is restarting  
(18:21) &lt;tfr_&gt;https://buildserver.deegree.org/manage/pluginManager/updates/  
(18:24) &lt;tfr_&gt;bye  
(18:24) &lt;copierrj&gt;bye  
