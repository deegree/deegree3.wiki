# TMC Meeting Minutes 2018-05-25

(10:54) - Sie sind nun in #deegree  
(10:54) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(10:54) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(10:57) - dstenger joined  
(11:00) &lt;dstenger&gt;Hi  
(11:00) - tfr42 joined  
(11:00) &lt;tfr42&gt;hi!  
(11:01) &lt;dstenger&gt;https://hangouts.google.com/call/AnyDZWzfK3ea7n0tb-giAAEI  
(11:06) &lt;StephanR&gt;Hi  
(11:12) &lt;ndrs&gt;Hi (Andreas here)  
(11:14) &lt;dstenger&gt;http://wiki.deegree.org/deegreeWiki/GettingInvolved#IRC_Channel  
(11:14) &lt;dstenger&gt;Hi  
(11:14) &lt;tfr42&gt;hi  
(11:14) &lt;StephanR&gt;Hi  
(11:14) &lt;tfr42&gt;Hi @ndrs  
(11:15) &lt;dstenger&gt;http://wiki.deegree.org/deegreeWiki/GettingInvolved.html#IRC_Channel  
(11:15) &lt;StephanR&gt;http://wiki.deegree.org/deegreeWiki/GettingInvolved.html  
(11:16) &lt;tfr42&gt;https://deegree.org/community  
(11:16) - copierrj joined  
(11:16) &lt;tfr42&gt;under IRC channel  
(11:16) &lt;copierrj&gt;hi  
(11:17) &lt;StephanR&gt;hi  
(11:17) &lt;dstenger&gt;Voice channel for meeting: https://hangouts.google.com/call/AnyDZWzfK3ea7n0tb-giAAEI  
(11:18) &lt;ndrs&gt;unfortunately I can't join you on voice due to the lack of a microphone  
(11:18) &lt;tfr42&gt;ok  
(11:19) &lt;tfr42&gt;we start with the last activities to update the infrastructure https://github.com/deegree/deegree3/issues/851  
(11:20) &lt;tfr42&gt;last week we archived the old moin moin wiki and de-installed the software  
(11:20) &lt;tfr42&gt;the old wiki is available http://wiki.deegree.org/deegreeWiki/  
(11:21) &lt;tfr42&gt;the community page on the website has been updated with information about IRC and the link to the OSGeo project page  
(11:21) &lt;tfr42&gt;https://deegree.org/community  
(11:22) &lt;tfr42&gt;main open issues with the infrastructure is the website for deegree.org currently running on joomla!  
(11:23) &lt;tfr42&gt;open discussion how to get rid of joomla!  
(11:25) &lt;tfr42&gt;github pages is an option  
(11:25) &lt;tfr42&gt;question is how to migrate the current website from joomla to github pages  
(11:26) &lt;tfr42&gt;any ideas?  
(11:32) &lt;tfr42&gt;conclusion from our discussion  
(11:33) &lt;tfr42&gt;we will start with a simple web site on github pages  
(11:33) &lt;StephanR&gt;I will have a look and try to create a prototype for a possible migrtion for the next TMC meeting  
(11:34) &lt;StephanR&gt;There i will focus on simplicity and an light theme  
(11:34) &lt;tfr42&gt;perfect! +1  
(11:36) &lt;tfr42&gt;can you open a new issue for this activity please?  
(11:36) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/851 is overloaded  
(11:38) &lt;tfr42&gt;Last point about the infrastructure  
(11:39) &lt;tfr42&gt;Release 3.4.0 final has been tested with recent OGC CITE tests on JDK 8.  
(11:39) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/851#issuecomment-389877079  
(11:40) &lt;tfr42&gt;Findings about OpenJDK and Oracle JDK are documented here https://github.com/deegree/deegree3/issues/905  
(11:43) &lt;tfr42&gt;goal is to get 3.4.0 running on OpenJDK 8 as well  
(11:43) &lt;tfr42&gt;root analysis needed  
(11:46) &lt;tfr42&gt;proposal https://github.com/deegree/deegree3/issues/905#issuecomment-392000897  
(11:47) &lt;tfr42&gt;good idea to use a certified JDK instead of the debian OpenJDK package  
(11:56) &lt;copierrj&gt;http://repos.azulsystems.com/  
(11:59) &lt;tfr42&gt;Ok, we (tfr42 and dstenger) will install and re-run the CITE test for WMTS  
(11:59) &lt;tfr42&gt;ok  
(11:59) &lt;tfr42&gt;last imporant issue  
(11:59) &lt;tfr42&gt;the announcement  
(12:00) &lt;tfr42&gt;for the 3.4.0 release.  
(12:00) &lt;tfr42&gt;The deegree development team is pleased to announce the final release 3.4.0 of deegree web services.  Please note that deegree 3.3 is reaching end-of-life and there may be one more patch release later this year for it - if need. There are still some pending pull requests. We kindly remind all committers to support the TMC to get pull requests handled.  If you have not upgraded to at least deegree 3.4, we encourage you to do so as soon  
(12:00) &lt;copierrj&gt;+1  
(12:02) &lt;dstenger&gt;+1  
(12:03) &lt;tfr42&gt;ok  
(12:03) &lt;tfr42&gt;the text is cropped  
(12:03) &lt;tfr42&gt;sorry  
(12:03) &lt;tfr42&gt;last sentence  
(12:03) &lt;tfr42&gt;If you have not upgraded to deegree 3.4, we encourage you to do so as soon as possible. The deegree 3.4.x line requires at least JDK 8 as a runtime environment. So, please be prepared to upgrade your environment soon!  
(12:04) &lt;copierrj&gt;+1  
(12:04) &lt;StephanR&gt;+1  
(12:04) &lt;tfr42&gt;I will prepare then the announcement  
(12:04) &lt;tfr42&gt;and post it to deegree mailing list and OSGeo list as well  
(12:05) &lt;copierrj&gt;+1  
(12:05) &lt;dstenger&gt;+1  
(12:05) &lt;StephanR&gt;+1  
(12:05) &lt;tfr42&gt;perfect  
(12:05) &lt;tfr42&gt;Next meeting  
(12:07) &lt;tfr42&gt;Friday 15th June 2018, 11-12 CEST  
(12:07) &lt;copierrj&gt;+1  
(12:09) &lt;tfr42&gt;next time https://github.com/deegree/deegree3/issues/903  
(12:09) &lt;tfr42&gt;please have a look and comment  
(12:09) &lt;StephanR&gt;+1 (next meeting)  
(12:09) &lt;tfr42&gt;+1  
