# TMC Meeting Minutes 2020-05-08

(11:00) &lt;stenger&gt;Hi  
(11:00) - tfr42 joined  
(11:00) &lt;tfr42&gt;Hi  
(11:01) &lt;stenger&gt;Hi  
(11:02) &lt;tfr42&gt;Do we have a google talk link already?  
(11:02) - copierrj joined  
(11:02) &lt;copierrj&gt;hi  
(11:03) &lt;stenger&gt;https://hangouts.google.com/call/Xy3Ht_roB2cIdDY058aKAAEI  
(11:04) &lt;StephanR&gt;Hi  
(11:05) &lt;tfr42&gt;What do we want to talk about today?  
(11:05) &lt;tfr42&gt;Release 3.4.13  
(11:05) &lt;StephanR&gt;I started the protocol and will join later, as i am currently in another video-call  
(11:05) &lt;tfr42&gt;Status of OGC compliance tests  
(11:05) &lt;tfr42&gt;open issues  
(11:07) &lt;tfr42&gt;status of ci system (link from github to jenkins blue ocean)  
(11:08) &lt;tfr42&gt;SSL certificate for deegree.org and plaza  
(11:09) &lt;copierrj&gt;PRs  
(11:09) &lt;tfr42&gt;SSL certificate for ~~deegree.org~~ and plaza.deegree.org  
(11:09) &lt;tfr42&gt;Anything else?  
(11:09) &lt;tfr42&gt;Ok, let's start with release 3.4.13  
(11:10) &lt;tfr42&gt;It has been released and published to the website and nexus  
(11:11) &lt;tfr42&gt;This version 3.4.13 has been tested against the current OGC CITE tests  
(11:13) &lt;tfr42&gt;The outcome of these tests is that deegree 3.4.13 is not passing the OGC CITE tests for WMS and WFS  
(11:14) &lt;tfr42&gt;The issues reported by OGC TEAM Engine shall be reported in deegree issue tracker https://github.com/deegree/deegree3/issues  
(11:18) &lt;tfr42&gt;The OGC compliance badge we will based on release version 3.4.12  
(11:21) &lt;tfr42&gt;the OGC compliance badge renewal is done in an annual interval and as in the past years we use the current release version for this.  
(11:28) &lt;stenger&gt;New issue for failing OGC CITE tests: https://github.com/deegree/deegree3/issues/1062  
(11:30) &lt;tfr42&gt;The motion of the TMC members is to remove the outdated CITE tests from the maven build and to replace then by an post build action using the official OGC team engine with the current release versions of the OGC ETS for the standards deegree is implementing.  
(11:30) &lt;copierrj&gt;+1  
(11:32) &lt;stenger&gt;+1  
(11:33) &lt;StephanR&gt;+1  
(11:33) &lt;tfr42&gt;+1  
(11:33) &lt;stenger&gt;Test suites which are available on Docker Hub: https://hub.docker.com/u/ogccite  
(11:34) &lt;tfr42&gt;Then to current open issues  
(11:34) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1060  
(11:43) &lt;tfr42&gt;The motion of the TMC members is to select one or two example workspaces from the current maven build for example the utah workspace and to incorporate this workspace(s) and setup into the build pipeline to provide demo services based on the current version.  
(11:43) &lt;stenger&gt;+1  
(11:43) &lt;copierrj&gt;+1  
(11:45) &lt;tfr42&gt;+1  
(11:45) &lt;StephanR&gt;+1  
(11:45) &lt;tfr42&gt;see issue https://github.com/deegree/deegree3/issues/1063  
(11:47) &lt;tfr42&gt;One short thought about this one https://github.com/deegree/deegree3/issues/1061  
(11:56) &lt;tfr42&gt;The TMC has the motion to remove the OGC webservice client from the console as described in issue #1061.  
(11:56) &lt;stenger&gt;+1  
(11:56) &lt;copierrj&gt;+1  
(11:56) &lt;tfr42&gt;+1  
(11:56) &lt;StephanR&gt;+1  
(11:58) &lt;tfr42&gt;About SSL certifcate notice  
(11:59) &lt;StephanR&gt;i plan to update the ssl mangagement scripts today in the afternoon  
(12:00) &lt;copierrj&gt;next meeting?  
(12:01) &lt;tfr42&gt;22nd of May  
(12:01) &lt;tfr42&gt;Would that be ok?  
(12:01) &lt;copierrj&gt;11:00h - 12:00h CES  
(12:01) &lt;copierrj&gt;+1  
(12:01) &lt;StephanR&gt;+1  
(12:01) &lt;tfr42&gt;+1  
(12:01) &lt;stenger&gt;+1  
(12:02) &lt;copierrj&gt;bye  
(12:02) &lt;stenger&gt;bye  
(12:02) &lt;StephanR&gt;bye  
