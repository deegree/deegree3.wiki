# TMC Meeting Minutes 2019-05-10

(10:54) - Sie sind nun in #deegree  
(10:54) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(10:54) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(10:58) - dstenger joined  
(11:00) &lt;dstenger&gt;Hello everyone  
(11:00) &lt;StephanR&gt;Hi  
(11:00) &lt;tfr42&gt;Hi  
(11:00) &lt;ndrs&gt;Hi  
(11:01) - copierrj joined  
(11:01) &lt;copierrj&gt;hi  
(11:01) &lt;dstenger&gt;Hi  
(11:02) &lt;tfr42&gt;Hi  
(11:02) - Markus__ joined  
(11:02) &lt;tfr42&gt;voice chat for today is https://hangouts.google.com/call/l1BFHzwkQiz97K2rqzXoAEEI  
(11:02) &lt;StephanR&gt;Hi  
(11:02) &lt;tfr42&gt;What's on our agenda for today?  
(11:02) &lt;Markus__&gt;Hi everybody  
(11:02) &lt;copierrj&gt;PRs?  
(11:03) &lt;copierrj&gt;hi  
(11:03) &lt;tfr42&gt;Last TMC chat log https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20190426  
(11:04) &lt;tfr42&gt;From last TMC meeting: https://github.com/deegree/deegree3/issues/953  
(11:04) &lt;tfr42&gt;FOSS4G presentation  
(11:04) &lt;tfr42&gt;and finally website  
(11:05) &lt;Markus__&gt;Is it possible to talk about the possible contributions from wetransform today?  
(11:06) &lt;tfr42&gt;Which contribtions?  
(11:06) &lt;copierrj&gt;which PRs?  
(11:07) &lt;ndrs&gt;Sory my hangouts session keeps crashing, so I'll be available via IRC only  
(11:07) &lt;tfr42&gt;Ok  
(11:08) &lt;tfr42&gt;Let's start with planned contributions provided by wetransform  
(11:08) &lt;tfr42&gt;Can you please post the headlines  
(11:09) &lt;tfr42&gt;general remark is to open feature requests in our github issue tracker  
(11:10) &lt;Markus__&gt;List of possible contributions:  
(11:10) &lt;Markus__&gt;- Changing of CRS subsystem to use PROJ 6.0+ instead of custom implementation  
(11:11) &lt;tfr42&gt;may be related is issue https://github.com/deegree/deegree3/issues/715  
(11:12) &lt;tfr42&gt;PROJ is a C library as far as I know no Java API available  
(11:13) &lt;tfr42&gt;anyhow any improvement to the CRS subsystem is appreciated  
(11:14) &lt;ndrs&gt;I guess in the docker age having JNI bindings is not as cumbersome as it used to be  
(11:15) - Markus__ quit (Ping timeout: 256 seconds)  
(11:15) &lt;tfr42&gt;github project of PROJ https://github.com/OSGeo/proj.4  
(11:18) &lt;tfr42&gt;Java bridge for PROJ is available https://github.com/OSGeo/proj.4/tree/master/jniwrap  
(11:19) &lt;tfr42&gt;this bridge requires Java 9+  
(11:20) - Markus__ joined  
(11:21) &lt;Markus__&gt;- Update Maven dependencies (fix security holes etc)  
(11:22) &lt;Markus__&gt;- Minor things we would propose using the usual channels  
(11:22) &lt;tfr42&gt;here we have couple PR such as log4j2 upgrade and JTS  
(11:23) &lt;tfr42&gt;regarding WFS 2.0 Startindex and count see https://github.com/deegree/deegree3/issues/648  
(11:28) &lt;tfr42&gt;Next scheduled developer meetings are FOSS4G 2019 in Bucharest  
(11:28) &lt;tfr42&gt;or in Germany, Essen at the LinuxHotel part of the FOSSGIS meetings  
(11:33) &lt;tfr42&gt;Next topic  
(11:33) &lt;tfr42&gt; https://github.com/deegree/deegree3/issues/953  
(11:36) &lt;tfr42&gt;Any new ideas how to address this issue?  
(11:36) &lt;tfr42&gt;Please add your ideas or comments to issue #953  
(11:45) &lt;tfr42&gt;The question is: What is the benifit of having versioning for deegree XML Schema files?  
(11:46) &lt;ndrs&gt;deegree will warn you/give errors if you try to e.g. run a 3.4 workspace with 3.3  
(11:53) &lt;tfr42&gt;First idea is to collect all XSD files from all over the project base and put them into a new maven module which is versioned during release process  
(11:54) &lt;copierrj&gt;I like the idea a lot!  
(11:55) &lt;tfr42&gt;Let's continue  
(11:56) &lt;tfr42&gt;The OGC Compliance Badge for deegree is available  
(11:56) &lt;tfr42&gt;The web site can be updated  
(11:56) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/773  
(11:59) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/970 was closed as new Compliance Badge is available.  
(12:01) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/979  
(12:03) &lt;tfr42&gt;Are you Ok with preparing a new release version 3.4.6 including PR https://github.com/deegree/deegree3/pull/972  
(12:03) &lt;tfr42&gt;+1  
(12:03) &lt;copierrj&gt;+1  
(12:03) &lt;dstenger&gt;+1  
(12:03) &lt;StephanR&gt;+1  
(12:03) &lt;tfr42&gt;Ok, will prepare the release  
(12:03) &lt;tfr42&gt;Next TMC meeting  
(12:03) &lt;copierrj&gt;24th of May 11:00h - 12:00h  
(12:04) &lt;StephanR&gt;+1  
(12:04) &lt;copierrj&gt;bye  
(12:04) &lt;StephanR&gt;bye  
(12:05) &lt;dstenger&gt;bye  
(12:05) - copierrj quit (Quit: Page closed)  
(12:05) &lt;ndrs&gt;bye  
(12:05) - ndrs left  
