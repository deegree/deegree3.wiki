# TMC Meeting Minutes 2018-06-15

(11:00) - Sie sind nun in #deegree  
(11:00) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(11:00) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(11:00) &lt;StephanR&gt;Hi  
(11:00) &lt;tfr42&gt;Hi  
(11:01) - copierrj joined  
(11:01) &lt;copierrj&gt;hi  
(11:01) &lt;StephanR&gt;Hi  
(11:01) &lt;tfr42&gt;Hi  
(11:01) &lt;dstenger&gt;Hi  
(11:01) &lt;dstenger&gt;https://hangouts.google.com/call/9wDM_rQjEPZVipFOYA1qAAEI  
(11:01) &lt;tfr42&gt;don't see you guys at hangout  
(11:04) &lt;tfr42&gt;OK  
(11:04) &lt;tfr42&gt;Then let's start  
(11:04) &lt;tfr42&gt;Welcome to the deegree TMC meeting  
(11:04) &lt;tfr42&gt;what is on our agenda for today?  
(11:06) &lt;tfr42&gt;Merging PR for 3.4 line?  
(11:06) &lt;copierrj&gt;+1  
(11:06) &lt;tfr42&gt;website updates and improvments  
(11:07) &lt;tfr42&gt;recent announcements to mailing lists and twitter  
(11:11) &lt;tfr42&gt;1) mailing list and announcements  
(11:11) &lt;tfr42&gt;2) changes to website  
(11:11) &lt;tfr42&gt;3) PR for 3.4  
(11:11) &lt;tfr42&gt;anything else?  
(11:12) &lt;StephanR&gt;Was this the last ? https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20180525  
(11:12) &lt;copierrj&gt;yes  
(11:14) &lt;tfr42&gt;shall we take the PR https://github.com/deegree/deegree-maven-plugin/pull/7 into the list?  
(11:14) &lt;tfr42&gt;@andrs: are you there?  
(11:17) &lt;tfr42&gt;Mail is out to mailing lists and twitter  
(11:18) &lt;tfr42&gt;https://sourceforge.net/p/deegree/mailman/message/36343481/  
(11:19) &lt;tfr42&gt;https://twitter.com/deegree_org/status/1007535150522159104  
(11:19) &lt;tfr42&gt;2) website has been updated too  
(11:20) &lt;tfr42&gt;check https://deegree.org/download  
(11:23) &lt;tfr42&gt;any feedback or anything to be added?  
(11:24) &lt;ndrs&gt;yes, I'm here, sorry  
(11:28) &lt;tfr42&gt;Regarding the website the news elements needs to be updated.  
(11:29) &lt;tfr42&gt;Anything the website  
(11:41) &lt;tfr42&gt;3) PR for 3.4  
(11:41) &lt;tfr42&gt;starting with https://github.com/deegree/deegree-maven-plugin/pull/7  
(11:42) &lt;tfr42&gt;@ndrs: anything to add from your side?  
(11:42) &lt;ndrs&gt;not really, I'm happy answering any questions you might have  
(11:46) &lt;tfr42&gt;Steps to integrate the changes into deegree build https://github.com/deegree/deegree3/issues/903  
(11:49) &lt;tfr42&gt;the jenkins build is failing  
(11:49) &lt;tfr42&gt;http://buildserver.deegree.org/view/All/job/deegree-maven-plugin/2273/  
(11:49) &lt;tfr42&gt;the known issue with javadoc  
(11:50) &lt;ndrs&gt;I can fix that by updating the pom  
(11:50) &lt;tfr42&gt;which JDK is needed at least to build it?  
(11:50) &lt;tfr42&gt;good  
(11:51) &lt;tfr42&gt;can you do that?  
(11:51) &lt;tfr42&gt;will you update the PR?  
(11:51) &lt;ndrs&gt;sure, just a second  
(11:51) &lt;ndrs&gt;yep  
(11:51) &lt;tfr42&gt;ok thanks  
(11:52) &lt;tfr42&gt;currently the job is configured with JDK 7 and Maven 3.0.3  
(11:53) &lt;ndrs&gt;is JDK 7 still needed?  
(11:53) &lt;tfr42&gt;No  
(11:53) &lt;tfr42&gt;we dropped JDK 7 support with final release of deegree 3.4.0  
(11:53) &lt;tfr42&gt;can I update the build job to JDK 8 and Maven 3.0.5  
(11:53) &lt;tfr42&gt;?  
(11:53) &lt;ndrs&gt;yes, please  
(11:54) &lt;tfr42&gt;done  
(11:55) &lt;tfr42&gt;ok, the job is still failing  
(11:55) &lt;tfr42&gt;let's postpone it for now  
(11:56) &lt;tfr42&gt;we will merge it as soon it has been updated to comply to the versions listed above  
(11:56) &lt;copierrj&gt;+1  
(11:56) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/907  
(11:56) &lt;ndrs&gt;ok  
(11:56) &lt;dstenger&gt;+1  
(11:56) &lt;StephanR&gt;+1  
(11:56) &lt;tfr42&gt;+1  
(11:58) &lt;tfr42&gt;OK, @ndrs: please drop a note when you have updated the PR  
(11:58) &lt;ndrs&gt;I just committed a fix  
(11:58) &lt;tfr42&gt;I see  
(11:58) &lt;tfr42&gt;let's merge it  
(11:58) &lt;dstenger&gt;+1  
(11:58) &lt;tfr42&gt;+1  
(11:58) &lt;StephanR&gt;+1  
(11:58) &lt;copierrj&gt;merged  
(11:58) &lt;tfr42&gt;Ok  
(11:59) &lt;ndrs&gt;thanks  
(11:59) &lt;tfr42&gt;Now the PR https://github.com/deegree/deegree3/pull/907  
(12:00) &lt;tfr42&gt;+1  
(12:00) &lt;copierrj&gt;+1  
(12:00) &lt;dstenger&gt;+1  
(12:00) &lt;StephanR&gt;+1  
(12:00) &lt;copierrj&gt;merged  
(12:01) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/901  
(12:02) &lt;copierrj&gt;+1  
(12:02) &lt;tfr42&gt;+1  
(12:02) &lt;dstenger&gt;+1  
(12:02) &lt;StephanR&gt;+1  
(12:04) &lt;copierrj&gt;merged  
(12:04) &lt;tfr42&gt;perfect!  
(12:05) &lt;tfr42&gt;Let's prepare 3.4.1 to keep our release stream flowing?  
(12:05) &lt;copierrj&gt;+1  
(12:05) &lt;tfr42&gt;+1  
(12:05) &lt;StephanR&gt;+1  
(12:05) &lt;dstenger&gt;+1  
(12:05) &lt;ndrs&gt;FYI, I just opened https://github.com/deegree/deegree-maven-plugin/pull/8 which should finally fix the Jenkins build  
(12:06) &lt;tfr42&gt;OK  
(12:06) &lt;tfr42&gt;next meeting  
(12:06) &lt;tfr42&gt;what about July 6th  
(12:06) &lt;tfr42&gt;11 to 12?  
(12:07) &lt;copierrj&gt;+1  
(12:07) &lt;dstenger&gt;+1  
(12:07) &lt;StephanR&gt;+1  
(12:07) &lt;tfr42&gt;Next meeting Friday 2018-07-06 11-12 CEST  
(12:07) &lt;tfr42&gt;bye  
(12:07) &lt;StephanR&gt;bye  
(12:07) &lt;tfr42&gt;And thank you  
(12:07) &lt;copierrj&gt;bye  
(12:07) &lt;tfr42&gt;talk to you soon  
(12:07) - copierrj quit (Quit: Page closed)  
(12:08) &lt;ndrs&gt;bye  
(12:08) - ndrs left  
