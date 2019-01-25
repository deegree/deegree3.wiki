# TMC Meeting Minutes 2019-01-25


(10:52) - Sie sind nun in #deegree  
(10:52) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(10:52) - Das Topic wurde von jmays am 10.11.2010 um 15:03:31 Uhr gesetzt  
(10:54) - tfr42 joined  
(10:55) - dstenger joined  
(11:00) &lt;tfr42&gt;Hi  
(11:00) &lt;StephanR&gt;Hi  
(11:00) &lt;tfr42&gt;Voice channel https://hangouts.google.com/call/rWBBi0xPlZL9ugjPzSK6AEEI  
(11:02) - copierrj joined  
(11:03) &lt;copierrj&gt;hi  
(11:03) &lt;tfr42&gt;https://hangouts.google.com/call/rWBBi0xPlZL9ugjPzSK6AEEI  
(11:04) &lt;tfr42&gt;What is on our agenda for today?  
(11:04) &lt;tfr42&gt;chat log from last TMC meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20190111  
(11:05) &lt;copierrj&gt;PR discussed last time: https://github.com/deegree/deegree3/pull/680/  
(11:05) &lt;copierrj&gt;TMC requested retest  
(11:18) &lt;tfr42&gt;The FOSSGIS Conference 2019 has published the programm. The deegree user meeting is taking place at Thursday 2019-03-14 see https://pretalx.com/fossgis2019/talk/7Z3TNX  
(11:22) &lt;tfr42&gt;Anything else for the agenda?  
(11:23) &lt;copierrj&gt;open PR  
(11:23) &lt;tfr42&gt;Other open PR?  
(11:23) &lt;tfr42&gt;Which one to start with?  
(11:24) &lt;copierrj&gt;oldest first?  
(11:26) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/661  
(11:28) &lt;tfr42&gt;is changing the schema for the WMS configuration  
(11:35) &lt;tfr42&gt;-1 not yet for 3.4  
(11:36) &lt;copierrj&gt;+1 (only adding config option)  
(11:36) &lt;dstenger&gt;0  
(11:36) &lt;StephanR&gt;+1 (because it only adds elements to the schema)  
(11:43) &lt;tfr42&gt;The PR is changing the WMS configuration file XSD and thus is not inline with idea that a change of a configuration file should not go into a bugfix version  
(11:44) &lt;tfr42&gt;which would be the next planned release 3.4.4  
(11:48) &lt;tfr42&gt;files at http://schemas.deegree.org/services/wms/3.4.0/ should not change for the 3.4. line  
(11:50) &lt;copierrj&gt;after more discussion: -1  
(11:50) &lt;StephanR&gt;so for me it is also now: 0  
(11:55) &lt;tfr42&gt;currently the build job http://buildserver.deegree.org/job/deegree-3.4-upload-schemas/ does not support to automatically generate new folders with changed schema file  
(11:56) &lt;tfr42&gt;the underlying script update-schemas.sh is not ready for that  
(11:56) &lt;tfr42&gt;yet  
(11:56) &lt;copierrj&gt;https://github.com/deegree/deegree3/issues/915  
(11:58) &lt;StephanR&gt;Example of config using url version  https://github.com/deegree/deegree3/blob/51cdd20dd335715e045c89dd351b668e112edec2/deegree-tests/deegree-wms-remoteows-tests/src/main/webapp/WEB-INF/workspace/services/wms.xml  
(12:03) &lt;copierrj&gt;https://github.com/deegree/deegree3/issues/953  
(12:11) &lt;tfr42&gt;And please have a look on these two issues https://github.com/deegree/deegree3/issues/942 and https://github.com/deegree/deegree3/issues/943  
(12:13) &lt;copierrj&gt;i'll have a look and report back on it asap  
(12:14) &lt;tfr42&gt;perfect, thanks  
(12:14) &lt;tfr42&gt;Next TMC meeting?  
(12:15) &lt;copierrj&gt;15 feb 11:00h?  
(12:15) &lt;tfr42&gt;+2  
(12:15) &lt;StephanR&gt;+1  
(12:15) &lt;copierrj&gt;bye  
(12:15) &lt;dstenger&gt;bye  
(12:15) &lt;StephanR&gt;bye  
(12:15) &lt;tfr42&gt;bye  
(12:20) - copierrj quit (Ping timeout: 256 seconds)  
(12:21) - dstenger quit (Quit: Page closed)  
