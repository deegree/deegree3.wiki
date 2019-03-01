# TMC Meeting Minutes 2019-03-01

(10:58) - Sie sind nun in #deegree  
(10:58) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(10:58) - Das Topic wurde von jmays am 10.11.2010 um 15:03:31 Uhr gesetzt  
(10:59) &lt;StephanR&gt;Hi  
(11:00) &lt;tfr42&gt;Hi  
(11:00) &lt;tfr42&gt;https://hangouts.google.com/call/iz2OZkXAcWEkHIXeUDVnAEEI  
(11:06) - copierrj joined  
(11:07) &lt;copierrj&gt;hi  
(11:07) &lt;tfr42&gt;Hi  
(11:07) &lt;tfr42&gt;the voice chat is https://hangouts.google.com/call/iz2OZkXAcWEkHIXeUDVnAEEI  
(11:08) &lt;StephanR&gt;hi  
(11:09) &lt;tfr42&gt;What is on our agenda for today?  
(11:10) &lt;copierrj&gt;issue: https://github.com/deegree/deegree3/pull/955  
(11:12) &lt;tfr42&gt;There is a new PR for updating the handbook adding a section how to deal with security https://github.com/deegree/deegree3/pull/958  
(11:21) &lt;tfr42&gt;can we vote on it?  
(11:21) &lt;copierrj&gt;+1  
(11:21) &lt;tfr42&gt;I think both PR are worthy a release  
(11:21) &lt;StephanR&gt;+1  
(11:21) &lt;tfr42&gt;+1  
(11:24) &lt;tfr42&gt;Travis CI is still failing  
(11:24) &lt;StephanR&gt;Travis CI has been joined a big player https://blog.travis-ci.com/2019-01-23-travis-ci-joins-idera-inc  
(11:24) &lt;tfr42&gt;But I propose to merge anyway  
(11:24) &lt;tfr42&gt;since our own Jenkins build job works fine  
(11:25) &lt;tfr42&gt;http://buildserver.deegree.org/job/deegree-3.4-master/  
(11:26) &lt;StephanR&gt;regarding layoff from travis https://twitter.com/hashtag/travisAlums  
(11:26) &lt;tfr42&gt;http://buildserver.deegree.org/view/misc/job/deegree-3.4-PR955/  
(11:26) &lt;tfr42&gt;see the failing unit test http://buildserver.deegree.org/view/misc/job/deegree-3.4-PR955/lastCompletedBuild/org.deegree$deegree-core-coverage/testReport/org.deegree.coverage.raster.cache/TestRasterCache/testMultiThreaded/  
(11:29) &lt;tfr42&gt;Ok, then let's merge PR #955 and #958  
(11:29) &lt;StephanR&gt;merged #955  
(11:29) &lt;StephanR&gt;merged #958  
(11:33) &lt;tfr42&gt;Shall more be included in the next release?  
(11:33) &lt;tfr42&gt;Other PR to merge?  
(11:34) &lt;StephanR&gt;yes, if they are not to big  
(11:34) &lt;tfr42&gt;OK  
(11:34) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/960  
(11:34) &lt;copierrj&gt;only a NPE fix  
(11:34) &lt;tfr42&gt;+1  
(11:34) &lt;StephanR&gt;+1  
(11:34) &lt;copierrj&gt;+1  
(11:34) &lt;StephanR&gt;merged #960  
(11:34) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/950  
(11:35) &lt;tfr42&gt;it's only the contribiton  
(11:52) &lt;tfr42&gt;-1  
(11:52) &lt;copierrj&gt;needs rework as discussed  
(11:52) &lt;tfr42&gt;will split it up into 2 seprate files  
(11:52) &lt;StephanR&gt;-1 for now  
(11:53) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/952  
(11:53) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/940  
(11:54) &lt;tfr42&gt;PR 952  
(11:54) &lt;tfr42&gt;+1  
(11:54) &lt;StephanR&gt;+1 #952  
(11:54) &lt;copierrj&gt;+1  
(11:54) &lt;StephanR&gt;merged #952  
(11:55) &lt;tfr42&gt;PR 940  
(11:55) &lt;tfr42&gt;+1  
(11:55) &lt;StephanR&gt;+1  
(11:55) &lt;copierrj&gt;+1  
(11:55) &lt;StephanR&gt;merged #940  
(11:56) &lt;tfr42&gt;shall we build 3.4.4 release?  
(11:56) &lt;copierrj&gt;+1  
(11:56) &lt;StephanR&gt;+1  
(11:56) &lt;tfr42&gt;+1  
(11:56) &lt;tfr42&gt;OK  
(11:56) &lt;tfr42&gt;I will start the release build  
(11:57) &lt;tfr42&gt;snapshot build has been started http://buildserver.deegree.org/job/deegree-3.4-master/166/console  
(12:03) &lt;tfr42&gt;15th March 2019 11-12  
(12:03) &lt;tfr42&gt;?  
(12:03) &lt;copierrj&gt;+1  
(12:04) &lt;copierrj&gt;Planned to read https://www.osgeo.org/wp-content/uploads/graduation_checklist.pdf for next meeting  
(12:05) &lt;StephanR&gt;+1  
