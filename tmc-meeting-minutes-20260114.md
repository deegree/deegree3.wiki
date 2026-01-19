# TMC Meeting Minutes 2026-01-14

(17:01) &lt;dstenger&gt;Hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) - tfr42 joined  
(17:03) - tfr54 joined  
(17:03) &lt;tfr54&gt;Hi  
(17:03) &lt;StephanR&gt;Hi  
(17:04) &lt;dstenger&gt;Is anyone preparing a voice channel?  
(17:04) &lt;StephanR&gt;https://meet.google.com/vyc-puty-wbc  
(17:15) &lt;tfr54&gt;Hi, and welcome to our first TMC meeting in 2026.  
(17:16) - copierrj joined  
(17:16) &lt;copierrj&gt;hi  
(17:16) &lt;StephanR&gt;Hi  
(17:16) &lt;StephanR&gt;https://meet.google.com/vyc-puty-wbc  
(17:16) &lt;tfr54&gt;Happy New Year and we wish everyone many successful merge requests!  
(17:17) &lt;tfr54&gt;What is on our agenda for today?  
(17:17) &lt;tfr54&gt;Chat log from last meeting  
(17:17) &lt;tfr54&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20251210  
(17:17) &lt;tfr54&gt;Any left overs from last year?  
(17:23) &lt;tfr54&gt;Releases have been prepared:  
(17:23) &lt;tfr54&gt;https://github.com/deegree/deegree3/releases/tag/deegree-3.6.5  
(17:23) &lt;tfr54&gt;https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-2.0.2  
(17:24) &lt;tfr54&gt;The website hasn't been updated yet, since a final check is still missing.  
(17:25) &lt;tfr54&gt;Hopefully this happens next week  
(17:27) &lt;tfr54&gt;Let's start with upgrading Jenkins  
(17:27) &lt;tfr54&gt;https://github.com/deegree/infrastructure/pull/114  
(17:27) &lt;copierrj&gt;+1  
(17:27) &lt;StephanR&gt;+1  
(17:27) &lt;tfr54&gt;+1  
(17:28) &lt;copierrj&gt;https://www.jenkins.io/doc/book/platform-information/support-policy-java/  
(17:29) &lt;copierrj&gt;we do indeed have to upgrade the JDK in the near feature  
(17:31) &lt;copierrj&gt;PR mergee  
(17:31) &lt;copierrj&gt;*merged  
(17:37) &lt;tfr54&gt;https://github.com/deegree/infrastructure/pull/115  
(17:37) &lt;tfr54&gt;Upgrade to JDK 21  
(17:37) &lt;copierrj&gt;+1  
(17:37) &lt;StephanR&gt;+1  
(17:37) &lt;dstenger&gt;+1  
(17:37) &lt;tfr54&gt;+1  
(17:38) &lt;copierrj&gt;merged  
(17:43) &lt;tfr54&gt;Before we continue with the new PR ... we need to wait for Jenkins  
(17:43) &lt;tfr54&gt;There is one issue opened recently  
(17:43) &lt;tfr54&gt;https://github.com/deegree/deegree3/issues/1919  
(17:43) &lt;log-bot&gt;deegree3#1919 java.net.MalformedURLException when importing official workspace  
(17:43) &lt;log-bot&gt;deegree3#1919  facescribe opened this issue on 2026-01-13 02:39 * updated 2026-01-13 02:39 * 0 comments  
(17:52) &lt;StephanR&gt;Looking at https://tomee.apache.org/comparison.html all variants of TomEE seem to include JSV and other libraries that possibly interfere with already present libraries.  
(17:52) &lt;tfr54&gt;In our documentation we do say:  
(17:52) &lt;tfr54&gt;A Java Servlet 6.0 compliant container is required. We recommend using the latest Apache Tomcat 10.1 release.  
(17:53) &lt;tfr54&gt;https://download.deegree.org/documentation/3.6.3/html/#_footnotedef_6  
(17:57) &lt;copierrj&gt;suggested response: The war files provided by the deegree project are explicitly targeting standalone servlet containers like Tomcat or Jetty. More advanced application (Jakarta EE) servers like TomEE include may components that are also packaged in our war files. Given that the crash occurs within a JSF backing beans seems to suggest that there is  
(17:57) &lt;copierrj&gt;some conflict between libraries packaged in our war file and libraries included in TomEE.  
(17:58) &lt;tfr54&gt;+1  
(17:58) &lt;StephanR&gt;+1  
(17:59) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1912  
(17:59) &lt;log-bot&gt;deegree3#1912 Fixed requesting of legend graphics each time the capabilities are requested [WMS]  
(17:59) &lt;log-bot&gt;deegree3#1912  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/legendSize-1105  
(17:59) &lt;log-bot&gt;deegree3#1912  build success at 2025-12-15 06:39 see https://buildserver.deegree.org/job/pull-request/job/PR-1912/1/display/redirect  
(18:01) &lt;dstenger&gt;+1  
(18:05) &lt;copierrj&gt;+1  
(18:07) &lt;StephanR&gt; +1 (added an remark comment so this can be found later)  
(18:09) &lt;tfr54&gt;+1  
(18:09) &lt;copierrj&gt;merged  
(18:09) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1913  
(18:09) &lt;log-bot&gt;deegree3#1913 Fixed empty GFI response on a FeatureType with multiple geometry columns [WMS]  
(18:09) &lt;log-bot&gt;deegree3#1913  lgoltz wants to merge 1 commits (3 files) from lat-lon:fix/geometryColumnGfi-1106  
(18:09) &lt;log-bot&gt;deegree3#1913  build success at 2025-12-15 12:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1913/1/display/redirect  
(18:14) &lt;dstenger&gt;+1  
(18:15) &lt;StephanR&gt;see https://github.com/deegree/deegree3/pull/1732 for context  
(18:15) &lt;log-bot&gt;deegree3#1732 CLOSED NOT-MERGEABLE Enhanced bbox requests without geometry property to consider all geometry properties (3.6) [enhancement,WFS]  
(18:15) &lt;log-bot&gt;deegree3#1732  lgoltz wants to merge 3 commits (14 files) from lat-lon:feature/multipleGeomProperties-9885-32-3.6  
(18:15) &lt;log-bot&gt;deegree3#1732  build success at 2025-06-10 17:51 see https://buildserver.deegree.org/job/pull-request/job/PR-1732/26/display/redirect  
(18:30) &lt;copierrj&gt;+1  
(18:35) &lt;StephanR&gt;0 (I see a change in behavior that will be included in an incremental update. As well as I could, with the provided information, could not see if the query against the database is narrowed or widened.)  
(18:46) &lt;tfr42&gt;0 let's postpone it to the next meeting and to get more information about this PR changes the behaviour  
(18:47) &lt;copierrj&gt;next meeting 27th of Januari?  
(18:47) &lt;copierrj&gt;*28th  
(18:47) &lt;tfr42&gt;+1  
(18:48) &lt;dstenger&gt;+1  
(18:48) &lt;StephanR&gt;+1 (17:00 - 18:00)  
(18:48) &lt;copierrj&gt;+1  
(18:48) &lt;tfr42&gt;And please add your comments to PR https://github.com/deegree/deegree3/pull/1913 so that we continue our discussion  
(18:48) &lt;log-bot&gt;deegree3#1913 Fixed empty GFI response on a FeatureType with multiple geometry columns [needs discussion,under review,WMS]  
(18:48) &lt;log-bot&gt;deegree3#1913  lgoltz wants to merge 1 commits (3 files) from lat-lon:fix/geometryColumnGfi-1106  
(18:48) &lt;log-bot&gt;deegree3#1913  build success at 2025-12-15 12:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1913/1/display/redirect  
(18:48) &lt;copierrj&gt;bye  
(18:48) &lt;tfr42&gt;Talk to you soon  
(18:48) &lt;tfr42&gt;bye  
