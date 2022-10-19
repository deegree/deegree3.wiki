# TMC Meeting Minutes 2022-10-05

(16:59) &lt;stenger&gt;Hi  
(16:59) &lt;copierrj&gt;hi  
(16:59) &lt;StephanR&gt;Hi  
(17:00) &lt;StephanR&gt;https://meet.google.com/bct-wizd-zcy  
(17:07) &lt;tfr42[m]&gt;Hi  
(17:08) &lt;stenger&gt;https://meet.google.com/bct-wizd-zcy  
(17:10) &lt;copierrj&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220921  
(17:10) &lt;StephanR&gt;So what is on the agend for today ?  
(17:11) &lt;tfr42[m]&gt;No open tasks from last meeting, so far I see  
(17:12) &lt;StephanR&gt;- pull request from infrastructure  
(17:12) &lt;StephanR&gt;- pull request for ogc-api  
(17:12) &lt;tfr42[m]&gt;- security warnings on github  
(17:12) &lt;StephanR&gt;- pull request for deegree3  
(17:13) &lt;tfr42[m]&gt;Open questions from the community  
(17:13) &lt;tfr42[m]&gt;https://github.com/deegree/deegree3/issues/1408  
(17:14) &lt;tfr42[m]&gt;https://github.com/deegree/deegree3/issues/1374  
(17:16) &lt;tfr42[m]&gt;related issue : https://github.com/deegree/deegree3/issues/1116  
(17:24) &lt;copierrj&gt;xml schema location: deegree-core/deegree-core-cs/src/main/resources/org/deegree/cs/persistence/deegree/d3/config  
(17:25) &lt;copierrj&gt;schemas.deegree.org/crs/3.4.0/crsdefinition.xsd  
(17:31) &lt;tfr42[m]&gt;The answer on this question requires quite some research on the code of the CRS subsystem of deegree. Currently no  committer is active and can answer this. You may consider to search for a similar CRS in the deegree configuration and try to adjust it to your needs.   
(17:32) &lt;stenger&gt;+1  
(17:33) &lt;tfr42[m]&gt;+1 (only the first 2 sentences)  
(17:33) &lt;StephanR&gt;+1  
(17:34) &lt;copierrj&gt;+1  
(17:34) &lt;tfr42[m]&gt;Then let's continue with PR for the infrastructure  
(17:35) &lt;tfr42[m]&gt;https://github.com/deegree/infrastructure/pull/49 upgrade Jenkins CI  
(17:35) &lt;copierrj&gt;+1  
(17:35) &lt;stenger&gt;+1  
(17:35) &lt;StephanR&gt;+1  
(17:36) &lt;tfr42[m]&gt;+1  
(17:37) &lt;copierrj&gt;merged  
(17:37) &lt;tfr42[m]&gt;https://github.com/deegree/infrastructure/pull/50 upgrade Nexus Repo  
(17:37) &lt;copierrj&gt;+1  
(17:38) &lt;StephanR&gt;+1  
(17:38) &lt;tfr42[m]&gt;+1  
(17:38) &lt;stenger&gt;+1  
(17:38) &lt;copierrj&gt;merged  
(17:38) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/51  
(17:41) &lt;copierrj&gt;+1  
(17:48) &lt;StephanR&gt;source project is at https://github.com/Seb3thehacker/sphinx-server  
(17:49) &lt;StephanR&gt;but the author did not provide a docker container  
(17:50) &lt;StephanR&gt;postponed  
(17:57) &lt;StephanR&gt;docker --version  
(17:57) &lt;StephanR&gt;Docker version 20.10.8, build 3967b7d  
(17:57) &lt;StephanR&gt;docker-compose --version  
(17:57) &lt;StephanR&gt;docker-compose version 1.28.5, build c4eb3a1f  
(18:01) - stenger72 joined  
(18:01) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1409  
(18:04) &lt;copierrj&gt;+1  
(18:04) &lt;StephanR&gt;+1  
(18:04) - stenger quit (Ping timeout: 252 seconds)  
(18:07) &lt;stenger72&gt;+1  
(18:07) &lt;tfr42[m]&gt;+1   
(18:07) &lt;copierrj&gt;merged  
(18:08) &lt;tfr42[m]&gt;https://github.com/deegree/deegree3/pull/1388  
(18:09) &lt;stenger72&gt;+1  
(18:09) &lt;StephanR&gt;+1  
(18:09) &lt;copierrj&gt;+1  
(18:09) &lt;tfr42[m]&gt;+1  
(18:10) &lt;copierrj&gt;merged  
(18:11) &lt;tfr42[m]&gt;Some PR for OGC API  
(18:11) &lt;tfr42[m]&gt;https://github.com/deegree/deegree-ogcapi/pull/31  
(18:11) &lt;copierrj&gt;+1  
(18:11) &lt;StephanR&gt;+1  
(18:11) &lt;stenger72&gt;+1  
(18:12) &lt;tfr42[m]&gt;+1  
(18:12) &lt;copierrj&gt;merged  
(18:12) &lt;tfr42[m]&gt;https://github.com/deegree/deegree-ogcapi/pull/43  
(18:14) &lt;stenger72&gt;+1  
(18:14) &lt;copierrj&gt;+-0  
(18:15) &lt;tfr42[m]&gt;+1  
(18:15) &lt;StephanR&gt;+1 (but i also would like to have an issue open on that topic)  
(18:16) &lt;copierrj&gt;merged  
(18:16) - stenger72 quit (Quit: Client closed)  
(18:16) - stenger joined  
(18:18) &lt;tfr42[m]&gt;https://github.com/deegree/deegree-ogcapi/issues/56  
(18:19) &lt;tfr42[m]&gt;https://github.com/deegree/deegree-ogcapi/pull/32  
(18:19) &lt;copierrj&gt;+1  
(18:20) &lt;StephanR&gt;+1  
(18:20) &lt;stenger&gt;+1  
(18:21) &lt;tfr42[m]&gt;+1  
(18:21) &lt;copierrj&gt;merged  
(18:22) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1397  
(18:22) &lt;StephanR&gt;+1  
(18:22) &lt;copierrj&gt;+1  
(18:22) &lt;stenger&gt;+1  
(18:23) &lt;tfr42[m]&gt;+1  
(18:23) &lt;copierrj&gt;merged  
(18:23) &lt;tfr42[m]&gt;I do propose to build a bugfix version for the deegree 3.4 line  
(18:23) &lt;copierrj&gt;+1  
(18:23) &lt;StephanR&gt;+1  
(18:23) &lt;tfr42[m]&gt;+1  
(18:24) &lt;stenger&gt;+1  
(18:24) &lt;tfr42[m]&gt;next version will be deegree-3.4.33  
(18:25) &lt;tfr42[m]&gt;Next meeting?  
(18:25) &lt;copierrj&gt;19th 17:00h  
(18:25) &lt;stenger&gt;+1  
(18:26) &lt;StephanR&gt;+1  
(18:26) &lt;tfr42[m]&gt;+1  
(18:26) &lt;copierrj&gt;+1  
(18:26) &lt;copierrj&gt;bye  
(18:26) &lt;stenger&gt;Bye  
(18:27) &lt;StephanR&gt;bye