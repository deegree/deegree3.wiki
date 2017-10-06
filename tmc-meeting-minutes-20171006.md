# TMC Meeting Minutes 06.10.2017 #  
(10:05) - Sie sind nun in #deegree  
(10:05) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(10:05) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(10:05) &lt;StephanR&gt;Hi  
(10:06) &lt;tfr42&gt;anybody else like to join the voice channel on Skype?  
(10:14) &lt;tfr42&gt;What are your goals for today? (we currently discuss this on Skype)  
(10:14) &lt;tfr42&gt;My goal for today is to get some pull request merged for 3.4 and/or 3.3 line and prepare are release version  
(10:18) &lt;copierrj&gt;I very much share that goal, additionally I also would like to share some thoughts about the future of the deegree initiative  
(10:19) &lt;copierrj&gt;specifically: bringing deegree up to (technically) modern standards  
(10:20) &lt;dstenger&gt;My goal for today is to prepare release 3.4 -&gt; Merge important pull requests, figure out important tasks/issues for this release.  
(10:22) &lt;StephanR&gt;My goal ist to talk about Infrastructure maintenance for the website  
(10:26) &lt;tfr42&gt;Schedule for today  
(10:26) &lt;tfr42&gt;approx 30 min about infrastructure  
(10:26) &lt;tfr42&gt;- Server  
(10:26) &lt;tfr42&gt;- Website  
(10:26) &lt;tfr42&gt; - blogmodule  
(10:27) &lt;tfr42&gt; - PHP update  
(10:27) &lt;tfr42&gt; - Support for SSL  
(10:27) &lt;tfr42&gt; - Mailing List  
(10:27) &lt;tfr42&gt;  - shall we migrate the mailing lists to osgeo.org  
(10:33) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/Infrastructure  
(10:37) &lt;tfr42&gt;the wiki page is updated with the hint to the password safe  
(10:40) &lt;tfr42&gt;open issues  
(10:40) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/831  
(10:43) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/851  
(10:55) &lt;dstenger&gt;http://cite.deegree.org/deegree-webservices-3.4-RC3/  
(11:03) &lt;tfr42&gt;http://www.deegree.org/posts  
(11:03) &lt;tfr42&gt;that's the current blog module  
(11:08) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/636 (DNS issues with deegree.org)  
(11:11) &lt;tfr42&gt;added #636 to #851  
(11:12) &lt;tfr42&gt;Moving on with PR for 3.3 or 3.4 line  
(11:13) &lt;tfr42&gt;a very simple one  
(11:13) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/822  
(11:13) &lt;tfr42&gt;it's for 3.4 (master)  
(11:14) &lt;copierrj&gt;+1  
(11:14) &lt;StephanR&gt;+1  
(11:14) &lt;dstenger&gt;+1  
(11:15) &lt;copierrj&gt;merged  
(11:18) &lt;tfr42&gt;+1  
(11:18) &lt;tfr42&gt;for travis ci the issue is https://github.com/deegree/deegree3/issues/852  
(11:20) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/838  
(11:23) &lt;copierrj&gt;+1  
(11:23) &lt;dstenger&gt;+1  
(11:23) &lt;StephanR&gt;+1  
(11:23) &lt;tfr42&gt;+1  
(11:23) &lt;copierrj&gt;merged  
(11:23) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/780  
(11:24) &lt;dstenger&gt;+1  
(11:24) &lt;copierrj&gt;+1  
(11:24) &lt;StephanR&gt;+1  
(11:24) &lt;tfr42&gt;+1  
(11:24) &lt;copierrj&gt;merged  
(11:25) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/832  
(11:27) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/833  
(11:28) &lt;dstenger&gt;+1  
(11:29) &lt;tfr42&gt;+1  
(11:29) &lt;copierrj&gt;+1  
(11:29) &lt;StephanR&gt;+1  
(11:29) &lt;copierrj&gt;merged  
(11:31) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/796  
(11:33) &lt;copierrj&gt;+1  
(11:33) &lt;tfr42&gt;+1  
(11:33) &lt;dstenger&gt;+1  
(11:33) &lt;StephanR&gt;+1  
(11:34) &lt;copierrj&gt;merged  
(11:39) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/789  
(11:40) &lt;dstenger&gt;+1  
(11:40) &lt;copierrj&gt;+1  
(11:40) &lt;StephanR&gt;+1  
(11:40) &lt;tfr42&gt;+1  
(11:40) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/774  
(11:41) &lt;copierrj&gt;#789 merged  
(11:41) &lt;copierrj&gt;+1  
(11:41) &lt;tfr42&gt;+1  
(11:41) &lt;dstenger&gt;+1  
(11:42) &lt;StephanR&gt;+1  
(11:42) &lt;copierrj&gt;merged  
(11:43) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/752  
(11:43) &lt;copierrj&gt;(added comment to https://github.com/deegree/deegree3/pull/832)  
(11:43) &lt;dstenger&gt;+1  
(11:44) &lt;copierrj&gt;+1  
(11:44) &lt;StephanR&gt;+1  
(11:45) &lt;tfr42&gt;+1  
(11:45) &lt;copierrj&gt;merged  
(11:47) &lt;tfr42&gt;shall we prepare a release candidate version with the merged PR?  
(11:47) &lt;tfr42&gt;it will be 3.4-RC4  
(11:50) &lt;copierrj&gt;+1  
(11:50) &lt;dstenger&gt;+1  
(11:50) &lt;StephanR&gt;+1  
(11:50) &lt;tfr42&gt;for all PR which are labeled "stuck" will be closed during next meeting.  
(11:50) &lt;copierrj&gt;+1  
(11:50) &lt;tfr42&gt;+1  
(11:50) &lt;dstenger&gt;+1  
(11:50) &lt;StephanR&gt;+1  
(11:52) &lt;dstenger&gt;https://www.fossgis.de/wiki/FOSSGIS_Hacking_Event_2017_Nummer_9  
(11:52) &lt;dstenger&gt;Date: 08.-10. Dezember 2017  
(11:55) &lt;tfr42&gt;to get the 3.4 final release finally done  
(11:56) &lt;tfr42&gt;please give feedback if you can join  
(12:11) &lt;tfr42&gt;Please see issue https://github.com/deegree/deegree3/issues/853 if it collects the thoughts we talked about  
(12:24) &lt;tfr42&gt;next meeting will be Friday, 20 Oct 2017, 10-12 CET  
(12:24) &lt;tfr42&gt;same place  
(12:25) &lt;tfr42&gt;thanks for new  
(12:25) &lt;tfr42&gt;thanks for now  
(12:25) &lt;copierrj&gt;thanks!  
(12:25) &lt;dstenger&gt;Thanks  
(12:25) &lt;tfr42&gt;bye  
(12:25) &lt;copierrj&gt;bye  
(12:25) &lt;dstenger&gt;Bye  
(12:25) &lt;StephanR&gt;thx, bye  
(12:25) - copierrj quit (Quit: ChatZilla 0.9.93 [Firefox 54.0.1/20170628075643])