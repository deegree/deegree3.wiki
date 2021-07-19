# TMC Infrastructure Meeting Minutes 2021-07-15

(11:15) &lt;copierrj&gt;hi  
(11:15) &lt;StephanR&gt;Hi  
(11:15) &lt;StephanR&gt;https://meet.google.com/syc-jdnd-aes  
(11:15) &lt;tfr42&gt;hi  
(11:23) &lt;tfr42&gt;since last TMC meeting the Jenkins CI jobs caused a "no space left on device" error caused by growing deegree-compliance-test WAR files  
(11:24) &lt;tfr42&gt;to resolve the issue I removed all SNAPSHOT versions of deegree-compliance-tests from disk and the nexus repo  
(11:24) &lt;tfr42&gt;and I added a post build step to the Jenkins build pipeline  
(11:25) &lt;tfr42&gt;see the commit to master https://github.com/deegree/deegree3/commit/5b6812a47e9daac228d98c2aa98998cd4f8b9995  
(11:26) - You're not a channel operator (#deegree)  
(11:38) &lt;tfr42&gt;https://lists.osgeo.org/pipermail/discuss/2021-March/039258.html  
(11:38) &lt;tfr42&gt;https://lists.osgeo.org/pipermail/discuss/2021-March/039258.html  
(11:39) &lt;tfr42&gt;Changes to the pipeline remain on master. Do you agree?  
(11:39) &lt;StephanR&gt;+1 (regarding cleanup)  
(11:40) &lt;copierrj&gt;+1  
(11:40) &lt;tfr42&gt;Ok, then let's continue  
(11:40) &lt;tfr42&gt;What is on our agenda for today?  
(11:41) &lt;tfr42&gt;Replacement of deegree-maven plugin  
(11:47) &lt;tfr42&gt;Replacement of the build-in CITE integration tests by an external CITE TEAM eninge instance   
(11:47) &lt;tfr42&gt;get higher priority  
(11:50) &lt;StephanR&gt;Or replacement of the maven integration test with an non-maven approach of testing the current build (preferably docker based).  
(11:50) &lt;tfr42&gt;Issues are available on github issue tracker  
(11:52) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1072  
(11:54) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/773  
(11:54) &lt;tfr42&gt;Next topic is the contribution of a first implementation of OGC API - Features for deegree  
(11:55) &lt;tfr42&gt;The question how the code contribution can be organized  
(11:56) &lt;tfr42&gt;I do propose to create a new repo under the deegree organisation where the implemantation of the deegree OGC API family can be developed  
(11:57) &lt;tfr42&gt;the implementation is available at https://oaf.lat-lon.de/deegree-services-oaf/datasets/  
(11:58) &lt;tfr42&gt;the documentation https://oaf.lat-lon.de/deegree-services-oaf/documentation/index.html  
(11:58) &lt;copierrj&gt;suggestion for a repo name: deegree-oaf   
(12:00) &lt;tfr42&gt;this is the https://ogcapi.ogc.org/  
(12:01) &lt;tfr42&gt;I am fine with the name deegree-oaf  
(12:01) &lt;tfr42&gt;+1  
(12:03) &lt;tfr42&gt;I will create a repo with this name (working title)  
(12:03) &lt;tfr42&gt;Next meeting  
(12:03) &lt;tfr42&gt;2021-07-30 11-12 CEST  
(12:03) &lt;StephanR&gt;+1  
(12:03) &lt;copierrj&gt;+1  
(12:03) &lt;tfr42&gt;+1  
