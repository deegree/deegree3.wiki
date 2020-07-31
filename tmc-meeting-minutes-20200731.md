# TMC Meeting Minutes 2020-07-31

(11:00) &lt;StephanR&gt;Hi  
(11:01) &lt;stenger&gt;Hi  
(11:02) - tfr42 joined  
(11:02) &lt;tfr42&gt;HI  
(11:02) &lt;StephanR&gt;Hi  
(11:03) - copierrj joined  
(11:03) &lt;stenger&gt;Hi  
(11:03) &lt;copierrj&gt;hi  
(11:03) &lt;StephanR&gt;Hi  
(11:03) &lt;tfr42&gt;Voice channel for today is https://hangouts.google.com/call/uzqLpM11Nput_LIicOk2ACEI  
(11:05) &lt;tfr42&gt;OK, let's start... any open actions from last meeting?  
(11:05) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20200717  
(11:05) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1076  
(11:07) &lt;tfr42&gt;The build has been started http://buildserver.deegree.org/job/deegree-3.4/job/pull-request/job/PR-1076/  
(11:17) &lt;copierrj&gt;PR  
(11:17) &lt;copierrj&gt;?  
(11:17) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1074  
(11:18) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1075  
(11:18) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1070  
(11:18) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/1062  
(11:20) - tfr42 quit (Remote host closed the connection)  
(11:28) - tfr42 joined  
(11:28) &lt;copierrj&gt;hi  
(11:28) &lt;stenger&gt;+1  
(11:28) &lt;copierrj&gt;votes for 1074  
(11:28) &lt;copierrj&gt;+1  
(11:28) &lt;tfr42&gt;+1  
(11:28) &lt;StephanR&gt;+1  
(11:32) &lt;tfr42&gt;To drop Oracle JDK from Build server is in https://github.com/deegree/deegree3/issues/1077  
(11:32) &lt;stenger&gt;+1  
(11:32) &lt;tfr42&gt;+1  
(11:32) &lt;copierrj&gt;+1  
(11:32) &lt;StephanR&gt;+1  
(11:33) &lt;tfr42&gt;Then https://github.com/deegree/deegree3/issues/1075  
(11:39) &lt;tfr42&gt;I can offer to ask the OSGeo SAC team how to do this and what we need to do  
(11:39) &lt;copierrj&gt;+1  
(11:39) &lt;copierrj&gt;note: how about restricted?  
(11:40) &lt;StephanR&gt;+1 (when we have a plan for restricted libs)  
(11:40) &lt;tfr42&gt;Ok, I will ask for this as well.  
(11:41) &lt;copierrj&gt;https://github.com/deegree/deegree3/issues/1070  
(11:43) &lt;copierrj&gt;+1 (but only to TMC list)  
(11:43) &lt;StephanR&gt;+1 (TMC only)  
(11:43) &lt;tfr42&gt;+1  
(11:43) &lt;stenger&gt;+1  
(11:44) &lt;copierrj&gt;https://github.com/deegree/deegree3/issues/1062  
(11:44) &lt;stenger&gt;http://cite.deegree.org/deegree-webservices-3.4.12/services/wms130?FoRmAt=image/png&VeRsIoN=1.3.0&LaYeRs=cite:Lakes&CrS=CRS:84&BbOx=0.0016,-0.0012,0.0026,-0.0005&HeIgHt=7&ReQuEsT=GetMap&StYlEs=&WiDtH=10  
(11:45) &lt;stenger&gt;http://cite.deegree.org/deegree-webservices-3.4.13/services/wms130?FoRmAt=image/png&VeRsIoN=1.3.0&LaYeRs=cite:Lakes&CrS=CRS:84&BbOx=0.0016,-0.0012,0.0026,-0.0005&HeIgHt=7&ReQuEsT=GetMap&StYlEs=&WiDtH=10  
(11:48) &lt;tfr42&gt;The PR which might cause these problems is https://github.com/deegree/deegree3/pull/1020  
(11:50) &lt;stenger&gt;http://cite.deegree.org/deegree-webservices-3.4.13/services/wms130?&VERSION=1.3.0&REQUEST=GetMap&LAYERS=cite%3AStreams,cite%3ALakes,cite%3APonds,cite%3ABridges,cite%3ARoadSegments,cite%3ADividedRoutes,cite%3ABuildings,cite%3AMapNeatline&STYLES=&CRS=CRS:84&BBOX=-0.005,-0.0025,.005,0.0025&WIDTH=400&HEIGHT=200&FORMAT=image%2Fpng  
(11:51) &lt;stenger&gt;http://cite.deegree.org/deegree-webservices-3.4.12/services/wms130?&VERSION=1.3.0&REQUEST=GetMap&LAYERS=cite%3AStreams,cite%3ALakes,cite%3APonds,cite%3ABridges,cite%3ARoadSegments,cite%3ADividedRoutes,cite%3ABuildings,cite%3AMapNeatline&STYLES=&CRS=CRS:84&BBOX=-0.005,-0.0025,.005,0.0025&WIDTH=400&HEIGHT=200&FORMAT=image%2Fpng  
(11:57) &lt;tfr42&gt;We shall re-run the tests in an isolated setup where only one deegree WAR is installed on a Tomcat instance  
(11:57) &lt;tfr42&gt;May be we can use the docker images per version and re-run the tests for each version  
(12:01) &lt;copierrj&gt;vote: https://github.com/deegree/deegree3/pull/1076  
(12:02) &lt;tfr42&gt;+1  
(12:02) &lt;copierrj&gt;+1  
(12:02) &lt;StephanR&gt;+1  
(12:02) &lt;stenger&gt;+1  
(12:02) &lt;copierrj&gt;mreged  
(12:02) &lt;copierrj&gt;merged  
(12:02) &lt;copierrj&gt;release?  
(12:02) &lt;tfr42&gt;I wil re-run the release build  
(12:02) &lt;copierrj&gt;+1  
(12:02) &lt;tfr42&gt;+1  
(12:02) &lt;StephanR&gt;+1  
(12:03) &lt;stenger&gt;+1  
(12:03) &lt;copierrj&gt;next meeting 14th of august?  
(12:03) &lt;copierrj&gt;11:00h  
(12:03) &lt;copierrj&gt;+1  
(12:03) &lt;stenger&gt;+1  
(12:03) &lt;StephanR&gt;+1  
(12:03) &lt;tfr42&gt;+1  
(12:05) &lt;tfr42&gt;Till then  
(12:05) &lt;copierrj&gt;bye  
(12:05) &lt;StephanR&gt;bye  
