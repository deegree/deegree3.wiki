# TMC Meeting Minutes 2022-01-19

(17:01) &lt;tfr42&gt;hi  
(17:01) &lt;copierrj&gt;hi  
(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;Voice Channel: https://meet.google.com/cuo-gqjv-prg  
(17:03) &lt;tfr42&gt;What is on our agenda for today?  
(17:04) &lt;StephanR&gt;Meeting Minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220105  
(17:05) &lt;tfr42&gt;Issue about Apache Batik: https://github.com/deegree/deegree3/issues/966  
(17:07) &lt;tfr42&gt;CI for PR https://github.com/deegree/deegree3/pull/1263 is failing  
(17:08) &lt;copierrj&gt;suggestion for batik replacement: https://www.jfree.org/jfreesvg/  
(17:08) &lt;tfr42&gt;org.deegree.maven.WorkpacesIT fails with java.lang.Exception: Retrieving capabilities for WMS failed: Premature EOF  
(17:09) &lt;StephanR&gt;That may also be an SVG alternative https://github.com/blackears/svgSalamander  
(17:14) &lt;tfr42&gt;https://buildserver.deegree.org/view/Failing%20Jobs/job/deegree-3.4/job/pull-request/job/PR-1263/4/testReport/org.deegree.maven/WorkpacesIT/execute_2_/  
(17:15) &lt;tfr42&gt;Response after initial restart was: Error while processing request: org/apache/batik/util/XMLConstants  
(17:22) &lt;StephanR&gt;Regarding internal Batik dependencies there is a spaghetti monster graph for it https://xmlgraphics.apache.org/batik/install.html  
(17:24) &lt;StephanR&gt;Regarding the Class reference  org/apache/batik/util/XMLConstants seems to have moved to org.apache.batik.constants.XMLConstants  
(17:25) &lt;StephanR&gt;See https://github.com/apache/xmlgraphics-batik/blob/trunk/batik-constants/src/main/java/org/apache/batik/constants/XMLConstants.java  
(17:28) &lt;tfr42&gt;docker hub readme is not in sync with github readme  
(17:28) &lt;tfr42&gt;https://github.com/deegree/deegree3-docker which is up to date  
(17:29) &lt;tfr42&gt;and https://hub.docker.com/r/deegree/deegree3-docker/ is outdated  
(17:29) &lt;tfr42&gt;may relates to https://github.com/deegree/deegree3/issues/1172  
(17:37) &lt;tfr42&gt;https://hub.docker.com/r/deegree/deegree3-docker/tags  
(17:38) &lt;tfr42&gt;Ok, I will replace the section with the tags with the link to the tag page as posted above  
(17:42) &lt;StephanR&gt;Replaced the outdated displayed tags with a link to the docker hub tags page for that image  
(17:42) &lt;tfr42&gt;Then let's continue with Open PR   
(17:42) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1153  
(17:43) &lt;stenger&gt;+1  
(17:43) &lt;tfr42&gt;+1  
(17:43) &lt;copierrj&gt;+1  
(17:43) &lt;StephanR&gt;+1  
(17:45) &lt;copierrj&gt;emrged  
(17:45) &lt;copierrj&gt;merged  
(17:49) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1206  
(17:49) &lt;tfr42&gt;CI is failing  
(17:56) &lt;copierrj&gt;observation: deegree-tools-gml fails when compiling deegree without any profile enabled  
(17:56) &lt;copierrj&gt;deegree/deegree3/deegree-tools/deegree-tools-gml/src/main/java/org/deegree/tools/featurestoresql/config/FeatureStoreConfigWriter.java:[52,37] package org.deegree.sqldialect.oracle does not exist  
(18:01) &lt;stenger&gt;New issue: https://github.com/deegree/deegree3/issues/1268  
(18:04) &lt;copierrj&gt;next meeting: 2nd of februari 17:00h CET  
(18:04) &lt;stenger&gt;+1  
(18:04) &lt;copierrj&gt;+!  
(18:04) &lt;StephanR&gt;+1  
(18:04) &lt;tfr42&gt;+1  
(18:04) &lt;copierrj&gt;+1  
(18:05) &lt;tfr42&gt;bye  
(18:05) &lt;copierrj&gt;bye  
(18:05) &lt;StephanR&gt;bye  
(18:05) &lt;stenger&gt;bye  
