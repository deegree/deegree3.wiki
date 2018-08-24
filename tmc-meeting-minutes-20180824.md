# TMC Meeting Minutes 2018-08-24  

(10:59) - Sie sind nun in #deegree  
(10:59) - niven.freenode.net setzt den Mode: +ns   
(10:59) - services. setzt den Mode: -o StephanR   
(10:59) - niven.freenode.net: *** Notice -- TS for #deegree changed from 1535101175 to 1260430073  
(10:59) - services. setzt den Mode: +ct-s   
(10:59) - ChanServ joined  
(10:59) - services. setzt den Mode: +o ChanServ   
(10:59) - ChanServ hat das Topic gesetzt: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(11:00) - tfr42 joined  
(11:00) &lt;tfr42&gt;Hello!  
(11:01) &lt;StephanR&gt;Hi  
(11:02) - copierrj joined  
(11:03) &lt;tfr42&gt;Our google hangout link for today is https://hangouts.google.com/call/qwmyBy82l7CAp_EVgQsYAAEI  
(11:03) &lt;tfr42&gt;please join  
(11:06) &lt;tfr42&gt;Let's collect some topics for today  
(11:06) &lt;tfr42&gt;PR for deegree  
(11:06) &lt;tfr42&gt;OSGeoLive and deegree 3.4  
(11:06) &lt;tfr42&gt;Annual report for FOSS4G 2018  
(11:08) - dstenger joined  
(11:09) &lt;tfr42&gt;Open issues from last TMC meeting  
(11:10) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/914 is travis-ci failing  
(11:13) &lt;tfr42&gt;continue the discussion about API changes and preparing release 3.5  
(11:14) - ndrs joined  
(11:14) - ChanServ setzt den Mode: +o ndrs   
(11:15) &lt;tfr42&gt;Any other topic to discuss?  
(11:21) &lt;tfr42&gt;OK, then let's start with OSGeoLive  
(11:23) &lt;tfr42&gt;https://trac.osgeo.org/osgeolive/ticket/2047  
(11:23) &lt;tfr42&gt;should be done  
(11:24) &lt;tfr42&gt;I wil check with user kalxas if this issue can be closed  
(11:25) &lt;tfr42&gt;the fork still remains in deegree org on github  
(11:25) &lt;tfr42&gt;https://github.com/deegree/OSGeoLive  
(11:25) &lt;tfr42&gt;https://github.com/deegree/OSGeoLive-doc  
(11:25) &lt;tfr42&gt;can we keep it?  
(11:25) &lt;tfr42&gt;+1  
(11:25) &lt;dstenger&gt;+1  
(11:26) &lt;StephanR&gt;+1  
(11:28) &lt;tfr42&gt;Good  
(11:28) &lt;tfr42&gt;then FOSS4G annual report  
(11:29) &lt;tfr42&gt;the slides are  https://docs.google.com/presentation/d/1imiG7x09ry7lGvmS15FCVq2Z7yaICY00fcpXBK27TXY/edit?usp=sharing  
(11:29) &lt;tfr42&gt;and I can add a slide for deegree  
(11:29) &lt;tfr42&gt;anything important to mention?  
(11:30) &lt;tfr42&gt;version 3.4 was released  
(11:30) &lt;tfr42&gt;deegree on OSGeoLive has been upgraded to 3.4.1  
(11:31) &lt;tfr42&gt;improved community process and better guidelines on github  
(11:33) &lt;tfr42&gt;we have participated at the FOSSGIS 2018 in Germany and the FOSS4G-Europe 2018 in Portugal  
(11:36) &lt;tfr42&gt;OK, that's it!  
(11:36) &lt;tfr42&gt;Then let's move on with open PR for 3.4  
(11:37) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/918  
(11:43) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/916  
(11:48) &lt;tfr42&gt;@ndrs: We would like to keep the abstraction layer of sl4j and not to use log4j API directly  
(11:49) &lt;ndrs&gt;ok, I can have a look at what log4j2 offers here  
(11:51) &lt;copierrj&gt;we could also consider moving to logback  
(11:51) &lt;ndrs&gt;OTOH, keep in mind that log4j2 offers a bridge module to slf4j, so you can use anything slf4j has to offer while using the log4j2 API  
(11:51) &lt;ndrs&gt;see eg. https://stackoverflow.com/questions/41498021/is-it-worth-to-use-slf4j-with-log4j2  
(11:52) &lt;StephanR&gt;Do we have advantages with log4j 2 in comparsion to slf4j as a more generic API ?  
(11:55) &lt;ndrs&gt;well, I was just reading around and got the impression, that log4j2 offers everything that slf4j offers and more, plus it has loads of plugins for use with anything logging related out there  
(11:55) &lt;ndrs&gt;but that's just my gut feeling  
(11:56) &lt;tfr42&gt;We are close to 12:00  
(11:57) &lt;tfr42&gt;We are blocked by travis currently  
(11:57) &lt;tfr42&gt;I do propose to get travis fixed and then merge PR 918  
(11:57) &lt;dstenger&gt;+1  
(11:57) &lt;tfr42&gt;your votes  
(11:57) &lt;copierrj&gt;+1  
(11:57) &lt;tfr42&gt;+1  
(11:57) &lt;copierrj&gt;I'll have a look at the build later today  
(11:57) &lt;StephanR&gt;+1  
(11:57) &lt;tfr42&gt;ok  
(11:57) &lt;dstenger&gt;Thanks  
(11:58) &lt;tfr42&gt;regarding PR 916 please continue the discussion at github  
(11:59) &lt;ndrs&gt;ok  
(11:59) &lt;tfr42&gt;I do propose for all the other PR labled for milestone 3.4.3 we continue next time  
(11:59) &lt;copierrj&gt;+1  
(12:00) &lt;tfr42&gt;To wrap up  
(12:00) &lt;tfr42&gt;I will do check with OSGeo Live communit and the FOSS4G anual report  
(12:00) &lt;StephanR&gt;@ndrs; regarding the logging we made good results in using logback instead of slf4j  
(12:01) &lt;tfr42&gt;copierrj will check travis  
(12:01) &lt;tfr42&gt;@copierrj if you get travis working please drop me a note, then I can start the build  
(12:02) &lt;copierrj&gt;ok  
(12:04) &lt;tfr42&gt;and PR 914 should be included as well  
(12:04) &lt;copierrj&gt;agreed  
(12:05) &lt;tfr42&gt;if the PR 914 and 918 are passing travis we can build 3.4.3 release  
(12:05) &lt;tfr42&gt;You agree?  
(12:05) &lt;ndrs&gt;before merging, maybe https://github.com/deegree/deegree-maven-plugin/pull/9 should be included as well, else the tests will fail  
(12:05) &lt;copierrj&gt;+1  
(12:05) &lt;dstenger&gt;+1  
(12:06) &lt;StephanR&gt;+1  
(12:07) &lt;tfr42&gt;How to deal with https://github.com/deegree/deegree-maven-plugin/pull/9?  
(12:08) &lt;tfr42&gt;I do propose to review it next time because we are 7 min over schedule  
(12:08) &lt;tfr42&gt;OK?  
(12:08) &lt;copierrj&gt;yes  
(12:08) &lt;ndrs&gt;sure  
(12:08) &lt;tfr42&gt;Perfect  
(12:08) &lt;copierrj&gt;that might result in PR 914 not being merged before next release  
(12:08) &lt;tfr42&gt;OK  
(12:09) &lt;tfr42&gt;When do we meet next?  
(12:09) &lt;tfr42&gt;in 2 weeks same time?  
(12:10) &lt;copierrj&gt;+1  
(12:10) &lt;tfr42&gt;2018-09-07 11-12 CET  
(12:10) &lt;tfr42&gt;thanks, till soon!  
(12:10) &lt;StephanR&gt;+1  
(12:13) &lt;tfr42&gt;bye  
(12:13) &lt;copierrj&gt;bye  
(12:13) &lt;StephanR&gt;bye  
