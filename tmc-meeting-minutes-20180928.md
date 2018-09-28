# TMC Meeting Minutes 2018-09-28

(10:56) - Sie sind nun in #deegree  
(10:56) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(10:56) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(10:57) &lt;tfr42&gt;Hi Stephan  
(10:58) &lt;tfr42&gt;This is today hangout https://hangouts.google.com/call/RTm3m_tSPhKHLQh55gyRAAEI  
(10:59) &lt;StephanR&gt;Hello Torsten  
(11:00) - copierrj joined  
(11:01) &lt;copierrj&gt;hi  
(11:01) &lt;StephanR&gt;Hi  
(11:01) &lt;tfr42&gt;Hi copierrj: todays hangout https://hangouts.google.com/call/RTm3m_tSPhKHLQh55gyRAAEI  
(11:02) &lt;tfr42&gt;What is on our agenda for today?  
(11:04) &lt;tfr42&gt;Travis-ci is still failing  
(11:04) &lt;tfr42&gt;related issues and PR  
(11:04) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/914  
(11:07) &lt;tfr42&gt;Please have a look on https://travis-ci.org/deegree/deegree3/builds/425662940?utm_source=github_status&utm_medium=notification  
(11:13) &lt;StephanR&gt;I think the dependency to oracle was included with PR https://github.com/deegree/deegree3/pull/887  
(11:22) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/928  
(11:24) &lt;tfr42&gt;let's wait for travis-ci  
(11:24) &lt;tfr42&gt;in the meanwhile we can continue with our agenda  
(11:26) &lt;tfr42&gt;Support of Oracle and OpenJDK in the future  
(11:26) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/End-of-Life-and-Support-Matrix  
(11:34) &lt;copierrj&gt;proposal: the deegree project should (exclusively) support OpenJDK  
(11:34) &lt;copierrj&gt;and drop community support for OracleSDK  
(11:37) &lt;tfr42&gt;I generally I follow your point  
(11:37) &lt;tfr42&gt;as an Open Source project deegree should rely on OpenJDK for build and runtime  
(11:37) &lt;copierrj&gt;https://adoptopenjdk.net/  
(11:38) &lt;StephanR&gt;Me too, expect i would like to remove the word exclusively  
(11:39) &lt;copierrj&gt;https://www.azul.com/downloads/zulu/  
(11:44) &lt;copierrj&gt;https://cdn.azul.com/zulu/pdf/cert.zulu10.3+5-jdk10.0.2-win_i686.zip.pdf  
(11:45) &lt;tfr42&gt;https://microbadger.com/images/deegree/deegree3-docker  
(11:49) &lt;tfr42&gt;As of the Java 11 release Oracle Inc. has changed it's license terms with regards the usage of Oracle JDK in productions systems. The TMC has the motion to fully move to OpenJDK and do not rely on Oracle JDK builds anymore.  
(11:50) &lt;tfr42&gt;Your vote for https://github.com/deegree/deegree3/issues/929  
(11:50) &lt;copierrj&gt;+1  
(11:51) &lt;StephanR&gt;+1  
(11:51) &lt;tfr42&gt;+1  
(11:52) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/928  
(11:52) &lt;tfr42&gt;Merge request  
(11:52) &lt;StephanR&gt;+1  
(11:52) &lt;tfr42&gt;your votes  
(11:52) &lt;tfr42&gt;ü1  
(11:52) &lt;tfr42&gt;+1  
(11:52) &lt;copierrj&gt;+1  
(11:52) &lt;copierrj&gt;merged  
(11:54) &lt;copierrj&gt;https://github.com/deegree/deegree3/commit/a5c660bda23ee6e5d66f923760f5c25f0a76ef85  
(12:00) &lt;tfr42&gt;The OSGeo Code Sprint for Java 9+ issue  
(12:00) &lt;tfr42&gt;https://wiki.osgeo.org/wiki/Java_2018_Code_Sprint  
(12:02) &lt;tfr42&gt;may be we can join  
(12:03) &lt;tfr42&gt;I would offer to prepare a wiki page as the other OSGeo projects has done  
(12:05) &lt;tfr42&gt;Ok, then next TMC meeting  
(12:06) &lt;copierrj&gt;October 12th  
(12:06) &lt;StephanR&gt;Same time 11-12 CET ?  
(12:06) &lt;tfr42&gt;same time 11-12  
(12:06) &lt;tfr42&gt;+1  
(12:06) &lt;StephanR&gt;+1  
(12:06) &lt;tfr42&gt;thank  
(12:07) &lt;copierrj&gt;+1  
(12:08) &lt;tfr42&gt;build for PR https://github.com/deegree/deegree3/pull/914 failed  
(12:08) &lt;tfr42&gt;if rebasing solves the issue I am fine with merging it  
(12:08) &lt;copierrj&gt;+1  
(12:08) &lt;StephanR&gt;+1  
(12:09) &lt;copierrj&gt;bye  
(12:09) &lt;tfr42&gt;bye  
