# TMC Meeting Minutes 2019-09-20

(11:02) &lt;tfr42&gt;Hi  
(11:02) &lt;StephanR&gt;Hi  
(11:03) - copierrj joined  
(11:03) &lt;copierrj&gt;hi  
(11:03) &lt;dstenger&gt;Hi  
(11:03) &lt;dstenger&gt;Voice channel: https://hangouts.google.com/call/wtQo1GkbMeeoRESSBNlNAEEI  
(11:04) &lt;StephanR&gt;Hi  
(11:06) &lt;tfr42&gt;OK, what's on our agenda for today?  
(11:06) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/953 Implement new xml schema version strategy  
(11:07) &lt;tfr42&gt;OK  
(11:07) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1001 &gt; Migrate handbook from Sphinx to asciidoc  
(11:07) &lt;copierrj&gt;pull requests  
(11:09) &lt;tfr42&gt;Short discussion about https://github.com/deegree/deegree3/issues/1002  
(11:11) &lt;tfr42&gt;That's it, let's start with #953  
(11:23) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/master/deegree-services/deegree-services-wfs/src/main/java/org/deegree/services/wfs/WFSProvider.java#L66  
(11:24) &lt;StephanR&gt;disabled check at:  
(11:24) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/master/deegree-services/deegree-services-commons/src/api/java/org/deegree/services/controller/AbstractOWS.java#L250  
(11:25) &lt;StephanR&gt;wrong line correct line is:  
(11:25) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/master/deegree-services/deegree-services-commons/src/api/java/org/deegree/services/controller/AbstractOWS.java#L298  
(11:47) &lt;tfr42&gt;To sum up our discussion  
(11:49) &lt;tfr42&gt;we want to get rid of the version string on the code level within the resources under /META-INF/  
(11:50) &lt;tfr42&gt;when building a release version of deegree all schema files are published at http://schemas.deegree.org/[major.minor.increment] automatically  
(11:52) &lt;tfr42&gt;the attribute "configVersion" of all configuration files shall be optional with value ANY  
(12:01) &lt;copierrj&gt;+1  
(12:01) &lt;dstenger&gt;+1  
(12:04) &lt;StephanR&gt;+1  
(12:05) &lt;tfr42&gt;additional to the proposed resources for the schema files a symbolic link like http://schemas.deegree.org/recent/[grouping]/[name].xsd should be available  
(12:12) &lt;StephanR&gt;https://docs.travis-ci.com/user/reference/trusty  
(12:12) &lt;tfr42&gt;short comment about PR #1001 - we add a list of open PR which effect the handbook to the related issue #858  
(12:14) &lt;tfr42&gt;shall be stuck with trusty or shall we drop Oracle JDK 8 from travis ci?  
(12:15) &lt;tfr42&gt;We propose to stay on Xenial and drop Oracle JDK 8.  
(12:15) &lt;tfr42&gt;Your votes  
(12:16) &lt;copierrj&gt;+1  
(12:16) &lt;StephanR&gt;0  
(12:16) &lt;dstenger&gt;0  
(12:17) &lt;tfr42&gt;we still have Oracle JDK 8 on http://buildserver.deegree.org  
(12:18) &lt;tfr42&gt;the build job is configure to use oracle JDK 8  
(12:18) &lt;tfr42&gt;+1  
(12:19) &lt;tfr42&gt;and I will prepare a PR for this  
(12:19) &lt;copierrj&gt;+1  
(12:19) &lt;dstenger&gt;+1  
(12:19) &lt;tfr42&gt;+1  
(12:19) &lt;StephanR&gt;+1  
(12:19) &lt;tfr42&gt;Next TMC meeting  
(12:20) &lt;copierrj&gt;11th of October  
(12:20) &lt;dstenger&gt;+1  
(12:20) &lt;StephanR&gt;+1  
(12:20) &lt;tfr42&gt;perfect  
