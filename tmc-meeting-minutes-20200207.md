# TMC Meeting Minutes 2020-02-07

(11:05) &lt;copierrj&gt;hi  
(11:05) &lt;copierrj&gt;sorry i'm late  
(11:05) &lt;tfr42&gt;https://hangouts.google.com/call/KSvmbTjaWv8-3-rnED2RAEEI  
(11:06) &lt;tfr42&gt;Hello everybody  
(11:06) &lt;StephanR&gt;hi  
(11:06) &lt;tfr42&gt;what is on our agenda for today?  
(11:08) &lt;copierrj&gt;https://github.com/deegree/deegree3/issues/886  
(11:09) &lt;tfr42&gt;Regressions erros for current snapshot build http://buildserver.deegree.org/job/deegree-3.4-master/lastBuild/testReport/  
(11:10) &lt;tfr42&gt;Open PR  
(11:10) &lt;tfr42&gt;Anything else?  
(11:10) &lt;tfr42&gt;open issues from last tmc meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20200124  
(11:21) &lt;tfr42&gt;https://raw.githubusercontent.com/deegree/deegree3/master/deegree-core/deegree-core-cs/src/main/resources/org/deegree/cs/persistence/deegree/d3/config/crs-definitions.xml  
(11:22) &lt;StephanR&gt;I was looking at https://github.com/deegree/deegree3/blob/master/deegree-core/deegree-core-cs/src/main/java/org/deegree/cs/components/IAxis.java#L53  
(11:36) &lt;tfr42&gt;Anyhow we have to distingu  
(11:37) &lt;tfr42&gt;Anyhow we have to distinguish two aspects, first the implementation of the proposed "hasLeftHandedSrs" method which should retrieve the required information from the crs-definition.xml file.  
(11:39) &lt;tfr42&gt;and the second aspect is how CCW/CW checks in the GeometryValidator depend on the CRS API and information in the deegree CRS database (aka crs-definition.xml file)  
(12:00) &lt;copierrj&gt;In order to calculate the orientation one needs an additional crs attribute (called by you: hasLeftHandedSrs). We would like to determine this attribute based on the exisiting deegree crs database (and not have a list of exceptions in code). If we understand correctly the hale project already has figured out how to do that. Would you be able to  
(12:00) &lt;copierrj&gt;write a 'hasLeftHandedSrs' like the one found in hale for use in deegree?  
(12:01) &lt;tfr42&gt;+1  
(12:01) &lt;StephanR&gt;+1  
(12:01) &lt;stenger&gt;+1  
(12:03) &lt;StephanR&gt;Test-Issue results Files:  
(12:03) &lt;StephanR&gt;https://ibb.co/K5M5xBh  
(12:03) &lt;StephanR&gt;https://ibb.co/vzW113y  
(12:04) &lt;copierrj&gt;next meeting 21feb 2020?  
(12:04) &lt;copierrj&gt;11:00h?  
(12:05) &lt;stenger&gt;+1  
(12:06) &lt;tfr42&gt;+1  
(12:06) &lt;StephanR&gt;+1  
(12:06) &lt;copierrj&gt;+1  