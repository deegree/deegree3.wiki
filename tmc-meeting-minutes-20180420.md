# TMC Meeting Minutes 2018-04-20

(11:00) - Sie sind nun in #deegree  
(11:00) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(11:00) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(11:00) &lt;stenger&gt;https://hangouts.google.com/call/osxgs7ukUqNgej72zPLpAAEI  
(11:00) &lt;StephanR&gt;Hi  
(11:00) &lt;stenger&gt;Hi  
(11:00) &lt;tfr42&gt;Hi  
(11:00) &lt;stenger&gt;Can you please follow the hangouts link?  
(11:02) &lt;tfr42&gt;Everyone on hangout?  
(11:03) - copierrj joined  
(11:03) &lt;tfr42&gt;hi  
(11:04) &lt;stenger&gt;Hi Reijer, we already created a phone call: https://hangouts.google.com/call/osxgs7ukUqNgej72zPLpAAEI  
(11:07) &lt;tfr42&gt;Last time we decided to release 3.4.  
(11:07) &lt;tfr42&gt;unfortunately the Jenkins build faild due to a regression  
(11:07) &lt;tfr42&gt;unfortunately the Jenkins build faild due to a regression  
(11:07) &lt;tfr42&gt;http://buildserver.deegree.org/job/deegree-3.4-master/145/  
(11:08) &lt;tfr42&gt;http://buildserver.deegree.org/job/deegree-3.4-master/org.deegree$deegree-core-coverage/145/testReport/junit/org.deegree.coverage.raster.cache/TestRasterCache/testMultiThreaded/  
(11:08) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/9d5b5057e5b299143090db3a6359d5e974455c4e/deegree-core/deegree-core-coverage/src/test/java/org/deegree/coverage/raster/cache/TestRasterCache.java#L409  
(11:12) &lt;tfr42&gt;error is not reproducable locally and on jenkins  
(11:13) &lt;tfr42&gt;the build is running  
(11:13) &lt;tfr42&gt;http://buildserver.deegree.org/job/deegree-3.4-master/147/console  
(11:14) &lt;tfr42&gt;so far no issues  
(11:14) &lt;tfr42&gt;let's have a look on some issues regarding the website and other open questions  
(11:16) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/859  
(11:19) &lt;copierrj&gt;http://apidoc.deegree.org/3.3.20/deegree-datastores/index.html results in 404  
(11:21) &lt;tfr42&gt;after 3.4.0 final I propose to remove all SNAPSHOT versions from http://apidoc.deegree.org  
(11:21) &lt;tfr42&gt;OK?  
(11:21) &lt;copierrj&gt;+1  
(11:21) &lt;StephanR&gt;+1  
(11:21) &lt;tfr42&gt;+1  
(11:22) &lt;stenger&gt;+1  
(11:23) &lt;tfr42&gt;for the missing javadoc we have issue https://github.com/deegree/deegree3/issues/899  
(11:24) &lt;tfr42&gt;any proposal how to continue with https://github.com/deegree/deegree3/issues/851  
(11:27) &lt;tfr42&gt;can we plan a installation session soon?  
(11:31) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/851#issuecomment-383041184  
(11:37) &lt;tfr42&gt;Please reserve 2018-05-18 10-12 for some system maintence tasks  
(11:38) &lt;tfr42&gt;Build is complete for SNAPSHOT  
(11:38) &lt;tfr42&gt;http://buildserver.deegree.org/job/deegree-3.4-master/147/console  
(11:38) &lt;tfr42&gt;Release Verison 3.4.0  
(11:38) &lt;tfr42&gt;next version: 3.4.1-SNAPSHOT  
(11:38) &lt;StephanR&gt;ok  
(11:39) &lt;tfr42&gt;http://buildserver.deegree.org/job/deegree-3.4-master/148/  
(11:39) &lt;tfr42&gt;keep fingers crossed  
(11:41) &lt;StephanR&gt;Old wiki: http://wiki.deegree.org/deegreeWiki  
(11:46) &lt;tfr42&gt;anything else  
(11:49) &lt;tfr42&gt;next tmc meeting  
(11:49) &lt;tfr42&gt;any proposals  
(11:50) &lt;tfr42&gt;2018-05-25 11-12  
(11:50) &lt;copierrj&gt;+1  
(11:50) &lt;tfr42&gt;+1  
(11:50) &lt;StephanR&gt;+1  
(11:50) &lt;stenger&gt;+1  
(11:51) &lt;tfr42&gt;talk to you soon  
(11:51) &lt;tfr42&gt;bye  
(11:51) &lt;copierrj&gt;bye  
(11:51) - copierrj quit (Quit: Page closed)  
(11:53) &lt;stenger&gt;https://hub.docker.com/r/deegree/deegree3-docker/tags/  
