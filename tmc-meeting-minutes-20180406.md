# TMC Meeting Minutes 2018-04-06

(10:50) - Sie sind nun in #deegree  
(10:50) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(10:50) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(11:00) - copierrj joined  
(11:24) - dstenger joined  
(11:25) - tfr42 joined  
(11:25) &lt;tfr42&gt;Hi all!  
(11:25) &lt;tfr42&gt;Sorry for being late  
(11:25) &lt;dstenger&gt;Hi  
(11:26) &lt;copierrj&gt;hi  
(11:26) &lt;StephanR&gt;Hi  
(11:26) &lt;tfr42&gt;are you on skype or google talk?  
(11:27) &lt;copierrj&gt;not sure if my skype is working  
(11:27) &lt;tfr42&gt;then let's go for google talk  
(11:27) &lt;copierrj&gt;ok  
(11:27) &lt;tfr42&gt;who has the link to invite all of us=  
(11:28) &lt;dstenger&gt;https://hangouts.google.com/call/yoIMxqa8YVWGi1xvnSkgAAEI  
(11:31) &lt;tfr42&gt;During the OSGeo Code at the 2018-03-19 we have merged some PR  
(11:33) &lt;tfr42&gt;the list of merged PR is https://github.com/deegree/deegree3/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Amerged+merged%3A2018-03-19+  
(11:33) &lt;tfr42&gt;one PR was left out  
(11:33) &lt;tfr42&gt;for discussion  
(11:33) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/890  
(11:34) &lt;tfr42&gt;the IRC chat https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20180319  
(11:34) &lt;tfr42&gt;your feedback to PR 890  
(11:35) &lt;tfr42&gt;+1  
(11:35) &lt;dstenger&gt;+1  
(11:35) &lt;StephanR&gt;+1  
(11:36) &lt;copierrj&gt;+1  
(11:37) &lt;copierrj&gt;merged  
(11:37) &lt;tfr42&gt;Any other urgent PR with a bug fix or so needs to be merged for 3.4.0?  
(11:39) &lt;tfr42&gt;This is the list of open PR for 3.4 milestone  
(11:39) &lt;tfr42&gt;https://github.com/deegree/deegree3/pulls?q=is%3Aopen+is%3Apr+milestone%3A3.4  
(11:39) &lt;copierrj&gt;none of those are required for 3.4 imho  
(11:39) &lt;tfr42&gt;all of them can be moved to next milestone 3.4.1  
(11:39) &lt;tfr42&gt;agreed?  
(11:39) &lt;StephanR&gt;+1  
(11:39) &lt;copierrj&gt;+1  
(11:39) &lt;dstenger&gt;+1  
(11:40) &lt;tfr42&gt;done  
(11:40) &lt;tfr42&gt;https://github.com/deegree/deegree3/pulls?utf8=%E2%9C%93&q=is%3Aopen+is%3Apr+milestone%3A3.4.1  
(11:40) &lt;dstenger&gt;https://github.com/deegree/deegree3/milestone/4  
(11:44) &lt;dstenger&gt;https://github.com/deegree/deegree3/milestones?state=open  
(11:47) &lt;tfr42&gt;shall we remove the milestone from all open Issues and replace it with a lable for version such as "3.4" or "3.3"?  
(11:54) &lt;tfr42&gt;I do agree that having the milestone for issues is currently misleading since we use the milestone for PR and issues but it has a different meaning  
(11:55) &lt;tfr42&gt;shall we remove the milestone for all issues for all open issues?  
(11:56) &lt;copierrj&gt;+1  
(11:56) &lt;dstenger&gt;+1  
(11:56) &lt;StephanR&gt;+1  
(11:56) &lt;tfr42&gt;+1  
(11:58) &lt;tfr42&gt;Ok, I will remove the milestone from all open issues and make a short post to the mailing list with our conclusion why we did it. Ok?  
(11:58) &lt;copierrj&gt;+1  
(11:58) &lt;StephanR&gt;+1  
(11:58) &lt;dstenger&gt;+1  
(12:00) &lt;tfr42&gt;Shall we prepare final release version 3.4.0?  
(12:00) &lt;copierrj&gt;+1!  
(12:00) &lt;tfr42&gt;your vote please?  
(12:00) &lt;dstenger&gt;+1  
(12:00) &lt;tfr42&gt;+1  
(12:00) &lt;StephanR&gt;+1  
(12:00) &lt;tfr42&gt;Who is going to do that?  
(12:03) &lt;tfr42&gt;This was the last announcement to the mailing lists regarding 3.4  
(12:03) &lt;tfr42&gt;https://sourceforge.net/p/deegree/mailman/message/36231097/  
(12:07) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/899  
(12:07) &lt;tfr42&gt;we have a minor issue for the javadoc build  
(12:08) &lt;tfr42&gt;I do not consider this as blocking the release  
(12:08) &lt;tfr42&gt;javadoc is generated but not aggregated  
(12:08) &lt;copierrj&gt;not blocking imho  
(12:08) &lt;tfr42&gt;I will publish the changes we made during the code sprint and we can fix it later  
(12:08) &lt;tfr42&gt;OK?  
(12:09) &lt;copierrj&gt;+1  
(12:09) &lt;StephanR&gt;+1  
(12:09) &lt;dstenger&gt;+1  
(12:09) &lt;tfr42&gt;I will start the build for release 3.4.0  
(12:10) &lt;dstenger&gt;I will install final version 3.4.0 on cite.deegree.org and test it with CITE tests.  
(12:21) &lt;tfr42&gt;I will change the website and remove the unstable marker for 3.4 and put 3.3 in the archive section.  
(12:21) &lt;copierrj&gt;+1  
(12:21) &lt;dstenger&gt;+1  
(12:21) &lt;StephanR&gt;+1  
(12:23) &lt;tfr42&gt;2018-03-20 at the same time?  
(12:23) &lt;tfr42&gt;11-12 CEST  
(12:23) &lt;copierrj&gt;+1  
(12:24) &lt;StephanR&gt;+1  
