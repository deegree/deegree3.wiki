# Meeting Minutes 2025-09-03

(17:00) &lt;StephanR&gt;Hi  
(17:02) &lt;tfr42&gt;Hi  
(17:02) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/jww-emse-bkb  
(17:08) &lt;dstenger&gt;Hi, I will join in a couple of minutes. Sorry for the delay.  
(17:12) &lt;copierrj&gt;hi  
(17:12) &lt;StephanR&gt;Hi  
(17:12) &lt;StephanR&gt;https://meet.google.com/jww-emse-bkb  
(17:14) &lt;copierrj&gt;have some trouble with my headset  
(17:15) &lt;tfr32&gt;Welcome to our TMC meeting!  
(17:15) &lt;tfr32&gt;Chat log from last meeting  
(17:15) &lt;copierrj&gt;🎉  
(17:16) &lt;tfr32&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250820  
(17:16) &lt;tfr32&gt;Any open tasks from last meeting?  
(17:16) &lt;tfr32&gt;We have released:  
(17:16) &lt;tfr32&gt;3.6.0 final and 3.5.16 deegree webservices  
(17:17) &lt;tfr32&gt;and 1.3.9 deegree ogcapi  
(17:18) &lt;tfr32&gt;All releases have been published on https://www.deegree.org/download/  
(17:19) &lt;tfr32&gt;All links besides documentation and schemas should work  
(17:19) &lt;tfr32&gt;The post release actions are to publish  
(17:19) &lt;tfr32&gt;HTML and PDF documentation  
(17:20) &lt;tfr32&gt;and all schema files  
(17:23) &lt;StephanR&gt;https://github.com/deegree/infrastructure/blob/main/jenkins/deegree-3.5-publish/Jenkinsfile  
(17:23) &lt;StephanR&gt;https://buildserver.deegree.org/view/misc/job/deegree-3.5/job/deegree-3.5-publish  
(17:24) &lt;tfr32&gt;We have to migrate the build job for 3.6 based on the job https://buildserver.deegree.org/job/deegree-3.5/job/deegree-3.5-publish/  
(17:24) &lt;tfr32&gt;Which should publish schema files and documentation artifacts  
(17:27) &lt;tfr32&gt;The fix which got the publish job working for deegree ogcapi is pushed to the branch https://github.com/deegree/infrastructure/tree/dstenger-patch-1  
(17:29) &lt;tfr32&gt;merged with https://github.com/deegree/infrastructure/pull/108  
(17:30) &lt;StephanR&gt;For the new jenkinsfile, the links have to be adapted to:  
(17:30) &lt;StephanR&gt;https://repo.deegree.org/service/rest/v1/search/assets/download?repository=public&maven.groupId=org.deegree&maven.artifactId=deegree-documentation&maven.baseVersion=3.6.0&maven.classifier=html&maven.extension=zip&sort=version  
(17:30) &lt;StephanR&gt;https://repo.deegree.org/service/rest/v1/search/assets/download?repository=public&maven.groupId=org.deegree&maven.artifactId=deegree-documentation&maven.baseVersion=3.6.0&maven.classifier=pdf&maven.extension=zip&sort=version  
(17:32) &lt;tfr32&gt;Let's prepare the pipeline for publishing offline and let's move on to the next topic  
(17:32) &lt;copierrj&gt;👍  
(17:32) &lt;tfr32&gt;Our presence on social media  
(17:33) &lt;tfr32&gt;For your information: X (formerly known as twitter) is inactive (login not possible anymore)  
(17:33) &lt;tfr32&gt;We have  
(17:33) &lt;tfr32&gt;https://fosstodon.org/@deegree  
(17:34) &lt;tfr32&gt;https://bsky.app/profile/osgeo-deegree.bsky.social  
(17:38) &lt;tfr32&gt;Next topic is our Jenkins which needs an update  
(17:38) &lt;tfr32&gt;https://github.com/deegree/infrastructure/pull/109  
(17:40) &lt;copierrj&gt;👍  
(17:40) &lt;StephanR&gt;+1  
(17:40) &lt;tfr32&gt;+1  
(17:40) &lt;copierrj&gt;+1  
(17:43) &lt;dstenger&gt;+1  
(17:43) &lt;copierrj&gt;merged  
(17:44) &lt;copierrj&gt;https://github.com/deegree/infrastructure/pull/110  
(17:44) &lt;copierrj&gt;+1  
(17:44) &lt;dstenger&gt;+1  
(17:44) &lt;StephanR&gt;+1  
(17:45) &lt;tfr42&gt;+1  
(17:45) &lt;tfr32&gt;+1  
(17:45) &lt;copierrj&gt;merged  
(17:48) &lt;tfr32&gt;Jenkins is restarting  
(17:48) &lt;tfr32&gt;Ok, then let's move on with PR  
(17:48) - tfr32 quit (Quit: Client closed)  
(17:49) &lt;copierrj&gt;https://plugins.jenkins.io/docker-build-step/  
(17:49) &lt;copierrj&gt;this plugin could be poorly maintained  
(17:51) &lt;tfr42&gt;Ok, then let's move on with PR  
(17:51) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1862  
(17:51) &lt;log-bot&gt;deegree3#1862 Fix rendering of Multipoints (3.5) [bug,WMS]  
(17:51) &lt;log-bot&gt;deegree3#1862  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/renderingMultipoints-738-3.5  
(17:51) &lt;log-bot&gt;deegree3#1862  build success at 2025-09-02 12:32 see https://buildserver.deegree.org/job/pull-request/job/PR-1862/1/display/redirect  
(17:51) &lt;tfr42&gt;and  
(17:51) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1861  
(17:51) &lt;log-bot&gt;deegree3#1861 Fix rendering of Multipoints (3.6) [bug,WMS]  
(17:51) &lt;log-bot&gt;deegree3#1861  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/renderingMultipoints-738-3.6  
(17:51) &lt;log-bot&gt;deegree3#1861  build success at 2025-09-02 12:51 see https://buildserver.deegree.org/job/pull-request/job/PR-1861/1/display/redirect  
(17:54) &lt;copierrj&gt;+1  
(17:55) &lt;StephanR&gt;+1 (for both)  
(17:55) &lt;dstenger&gt;+1 for both  
(17:57) &lt;tfr42&gt;+1 for both  
(17:57) &lt;copierrj&gt;both merged  
(17:58) &lt;tfr42&gt;Also for 3.6 and 3.5  
(17:58) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1860  
(17:58) &lt;log-bot&gt;deegree3#1860 NOT-MERGEABLE Fix SOAP WMS namespace (3.5) [bug]  
(17:58) &lt;log-bot&gt;deegree3#1860  dstenger wants to merge 2 commits (3 files) from lat-lon:fix/soapWmsNamespace-710-3.5  
(17:58) &lt;log-bot&gt;deegree3#1860  build success at 2025-08-26 12:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1860/1/display/redirect  
(17:58) &lt;tfr42&gt;and  
(17:58) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1859  
(17:58) &lt;log-bot&gt;deegree3#1859 NOT-MERGEABLE Fix SOAP WMS namespace [bug]  
(17:58) &lt;log-bot&gt;deegree3#1859  dstenger wants to merge 2 commits (3 files) from lat-lon:fix/soapWmsNamespace-710  
(17:58) &lt;log-bot&gt;deegree3#1859  build success at 2025-08-25 16:40 see https://buildserver.deegree.org/job/pull-request/job/PR-1859/1/display/redirect  
(18:00) &lt;copierrj&gt;+1  
(18:01) &lt;tfr42&gt;+1  
(18:01) &lt;tfr42&gt;for both  
(18:01) &lt;StephanR&gt;+1 (for both)  
(18:01) &lt;copierrj&gt;merged both  
(18:02) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/1858  
(18:02) &lt;log-bot&gt;deegree3#1858 SOAP WMS schema is not maintained in deegree3 repo [TMC discussion]  
(18:02) &lt;log-bot&gt;deegree3#1858  dstenger opened this issue on 2025-08-25 15:26 * updated 2025-08-25 15:26 * 0 comments  
(18:05) &lt;tfr42&gt;https://github.com/deegree/ogc-schemas  
(18:05) &lt;dstenger&gt;https://schemas.deegree.org/extensions/services/wms/1.3.0/  
(18:06) &lt;StephanR&gt;realated to https://github.com/deegree/deegree3/issues/954  
(18:06) &lt;log-bot&gt;deegree3#954 Improve schema.deegree.org handling and hosting [TMC discussion,website]  
(18:06) &lt;log-bot&gt;deegree3#954  stephanr opened this issue on 2019-01-25 11:21 * updated 2019-01-25 11:21 * 0 comments  
(18:07) - copierrj42 joined  
(18:09) &lt;tfr42&gt;and PR  
(18:09) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1857  
(18:09) &lt;log-bot&gt;deegree3#1857 NOT-MERGEABLE Upgraded maven dependencies and plugins to latest version [dependencies]  
(18:09) &lt;log-bot&gt;deegree3#1857  lgoltz wants to merge 3 commits (3 files) from lat-lon:fix/upgradeDependencies-3.6-XPLANBOX-4204  
(18:09) &lt;log-bot&gt;deegree3#1857  build success at 2025-08-30 16:33 see https://buildserver.deegree.org/job/pull-request/job/PR-1857/2/display/redirect  
(18:10) &lt;copierrj42&gt;+1  
(18:11) - copierrj quit (Ping timeout: 250 seconds)  
(18:11) &lt;tfr42&gt;+1  
(18:11) &lt;dstenger&gt;+1  
(18:14) &lt;tfr42&gt;https://github.com/deegree/deegree3/blob/14b993c45ad1145250b979942d555f686b592ea0/deegree-tools/deegree-tools-gml/pom.xml#L88  
(18:16) &lt;StephanR&gt;+1  
(18:16) &lt;copierrj42&gt;merged  
(18:17) - copierrj joined  
(18:19) &lt;tfr42&gt;We postpone PR  
(18:19) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1850  
(18:19) &lt;tfr42&gt;and   
(18:19) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1849  
(18:19) &lt;log-bot&gt;deegree3#1850  Fixes nil properties in GeoJSON (3.5) [bug,WFS,OGCAPI,core]  
(18:19) &lt;log-bot&gt;deegree3#1850  lgoltz wants to merge 2 commits (2 files) from lat-lon:fix/nilPropertiesGeoJson-512-3.5  
(18:19) &lt;log-bot&gt;deegree3#1850  build pending at 2025-09-03 16:17 see https://buildserver.deegree.org/job/pull-request/job/PR-1850/display/redirect  
(18:19) &lt;log-bot&gt;deegree3#1849 Fixes nil properties in GeoJSON (3.6) [bug,WFS,OGCAPI,core]  
(18:19) &lt;log-bot&gt;deegree3#1849  lgoltz wants to merge 2 commits (2 files) from lat-lon:fix/nilPropertiesGeoJson-512-3.6  
(18:19) &lt;log-bot&gt;deegree3#1849  build pending at 2025-09-03 16:17 see https://buildserver.deegree.org/job/pull-request/job/PR-1849/display/redirect  
(18:19) &lt;tfr42&gt;Shall we prepare a bugfix version for 3.5 and/or 3.6?  
(18:19) &lt;dstenger&gt;+1  
(18:19) &lt;copierrj&gt;+1  
(18:19) &lt;tfr42&gt;+1  
(18:19) &lt;StephanR&gt;+1  
(18:19) &lt;tfr42&gt;OK  
(18:20) &lt;StephanR&gt;Should i directly fix the website link regarding documentation point to https://download.deegree.org/documentation/3.6.0/deegree-documentation-3.6.0/ ?  
(18:21) - copierrj42 quit (Ping timeout: 250 seconds)  
(18:21) &lt;StephanR&gt;Or manually move the folder on the server (for the moment) until the script is fixed?  
(18:21) &lt;tfr42&gt;I am in favour to keep our old folder schema  
(18:21) &lt;StephanR&gt;+1 (move folder)  
(18:21) &lt;copierrj&gt;+1  
(18:22) &lt;tfr42&gt;There is a link to "current" to foward to the current version which would be now 3.6.0  
(18:22) &lt;copierrj&gt;+1  
(18:23) &lt;StephanR&gt;folder is renamed  
(18:25) &lt;tfr42&gt;The documentation is available but states for 3.6 that JDK 11 and Tomcat 9 is supported  
(18:26) &lt;tfr42&gt;Which is NOT correct  
(18:26) &lt;tfr42&gt;I will prepare a PR for those two versions mentioned in the documentation   
(18:26) &lt;copierrj&gt;great  
(18:26) &lt;tfr42&gt;and do propose to merge that PR before building 3.6.1  
(18:26) &lt;tfr42&gt;OK?  
(18:27) &lt;dstenger&gt;agree  
(18:27) &lt;copierrj&gt;+1  
(18:27) &lt;StephanR&gt;+1  
(18:27) &lt;tfr42&gt;Ok, cool!  
(18:27) &lt;tfr42&gt;Let's conclude the meeting for today  
(18:28) &lt;tfr42&gt;Next meeting in 2 weeks?  
(18:28) &lt;StephanR&gt;-1 (on vacation)  
(18:28) &lt;dstenger&gt;+1  
(18:28) &lt;copierrj&gt;+1  
(18:28) &lt;tfr42&gt;+1  
(18:28) &lt;copierrj&gt;17th of september 17:00h CET  
(18:29) &lt;tfr42&gt;@StephanR have great vacation!  
(18:29) &lt;copierrj&gt;bye  
(18:29) &lt;StephanR&gt;bye  
(18:29) &lt;tfr42&gt;Thank you and bye   
(18:30) &lt;dstenger&gt;Bye  
