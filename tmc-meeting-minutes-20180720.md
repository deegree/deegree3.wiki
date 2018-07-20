# TMC Meeting Minutes 2018-07-20

(10:58) - Sie sind nun in #deegree  
(10:58) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(10:58) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(11:01) &lt;tfr42&gt;Hi  
(11:03) &lt;StephanR&gt;Hi  
(11:03) - copierrj joined  
(11:03) &lt;copierrj&gt;hi  
(11:03) &lt;StephanR&gt;Hi  
(11:04) &lt;tfr42&gt;hi  
(11:04) &lt;tfr42&gt;https://hangouts.google.com/call/FpLf8qn8Sj62Yz_EfablAAEI  
(11:06) &lt;tfr42&gt;We are complete  
(11:06) &lt;tfr42&gt;let's start  
(11:06) &lt;tfr42&gt;what is on our agenda for today?  
(11:06) &lt;tfr42&gt;PR for the deegree maven plugin  
(11:06) &lt;StephanR&gt;PR for the plugin https://github.com/deegree/deegree-maven-plugin/pull/8  
(11:07) &lt;tfr42&gt;deegree 3.4 for OSGeoLive  
(11:07) &lt;tfr42&gt;https://trac.osgeo.org/osgeolive/ticket/2047  
(11:08) &lt;tfr42&gt;and the PR for deegree 3.4  
(11:08) &lt;tfr42&gt;https://github.com/deegree/deegree3/pulls  
(11:09) &lt;tfr42&gt;OK, that's it  
(11:09) &lt;tfr42&gt;so we start with the PR for the deegree maven plugin  
(11:09) &lt;tfr42&gt;https://github.com/deegree/deegree-maven-plugin/pull/8  
(11:11) &lt;tfr42&gt;+1  
(11:11) &lt;StephanR&gt;+1  
(11:11) &lt;copierrj&gt;+1  
(11:11) &lt;copierrj&gt;merged  
(11:12) &lt;StephanR&gt;The Job is http://buildserver.deegree.org/view/misc/job/deegree-maven-plugin/  
(11:12) &lt;tfr42&gt;http://buildserver.deegree.org/view/misc/job/deegree-maven-plugin/  
(11:14) &lt;tfr42&gt;it is missing a release job  
(11:17) &lt;tfr42&gt;we will manually release it  
(11:20) &lt;tfr42&gt;shall we upgrade from maven 3.0.5 to 3.5.3?  
(11:21) &lt;tfr42&gt;done  
(11:22) &lt;tfr42&gt;release plugin is activated  
(11:23) &lt;tfr42&gt;proposed version 2.0.0  
(11:23) &lt;tfr42&gt;with next version will be 2.0.1-SNAPSHOT  
(11:24) &lt;copierrj&gt;+1  
(11:24) &lt;StephanR&gt;+1  
(11:24) &lt;tfr42&gt;http://buildserver.deegree.org/view/misc/job/deegree-maven-plugin/2282/console  
(11:28) &lt;tfr42&gt;Jenkins plugins updated  
(11:28) &lt;tfr42&gt;I will restart Jenkins now  
(11:30) &lt;tfr42&gt;re-run release job with dry run only  
(11:30) &lt;tfr42&gt;http://buildserver.deegree.org/view/misc/job/deegree-maven-plugin/2283/console  
(11:31) &lt;StephanR&gt;output looks good, now started without dry run  
(11:31) &lt;tfr42&gt;ok, looks good  
(11:31) &lt;tfr42&gt;re-run for releasing  
(11:31) &lt;tfr42&gt;http://buildserver.deegree.org/view/misc/job/deegree-maven-plugin/2284/console  
(11:35) &lt;tfr42&gt;http://buildserver.deegree.org/view/misc/job/deegree-maven-plugin/2285/console  
(11:36) &lt;tfr42&gt;done  
(11:37) &lt;tfr42&gt; http://repo.deegree.org/content/repositories/releases/org/deegree/deegree-maven-plugin/2.0.0/  
(11:37) &lt;tfr42&gt;it is in the repo as well  
(11:40) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/914  
(11:42) &lt;tfr42&gt;Let's wait for travis to get it build  
(11:42) &lt;tfr42&gt;let's continue with the open PR for deegree  
(11:42) &lt;tfr42&gt;https://github.com/deegree/deegree3/pulls  
(11:45) &lt;tfr42&gt;as an example  
(11:45) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/726/  
(11:45) &lt;tfr42&gt;is this PR for 3.4.3 or shall go into 3.5?  
(11:45) &lt;tfr42&gt;your opinion  
(11:50) &lt;tfr42&gt;conclusions  
(11:51) &lt;tfr42&gt;1) a change to a configuration file is only accepted for major and minor version but NOT for bug fix versions!  
(11:52) &lt;tfr42&gt;2) a change to a configuration file needs an update of the version of the affected file  
(12:06) &lt;tfr42&gt;any idea how to continue?  
(12:09) &lt;StephanR&gt;I would propse a new label schemachange for pull requests to mark changes to the configuration xsd  
(12:09) &lt;tfr42&gt;new label added https://github.com/deegree/deegree3/pull/726/  
(12:09) &lt;tfr42&gt;https://github.com/deegree/deegree3/labels/schema%20change  
(12:11) &lt;tfr42&gt;i will prepare a list of PR for 3.4 which do NOT change deegree configuration files  
(12:11) &lt;tfr42&gt;all PR changing configuration will be labled with "schema change"  
(12:12) &lt;tfr42&gt;next TMC meeting on 24th of August  
(12:13) &lt;tfr42&gt;same time  
(12:13) &lt;tfr42&gt;OK?  
(12:13) &lt;copierrj&gt;+1  
(12:13) &lt;StephanR&gt;+1  
(12:13) &lt;tfr42&gt;+1  
(12:16) &lt;copierrj&gt;bye  
(12:16) &lt;StephanR&gt;bye  
