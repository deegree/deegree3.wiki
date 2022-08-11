# TMC Meeting Minutes 2022-08-10

(17:03) &lt;tfr&gt;Hi  
(17:03) &lt;stenger&gt;https://meet.google.com/gpv-eiio-syp  
(17:05) &lt;StephanR&gt;meeting-minutes from last time https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220727  
(17:06) &lt;tfr&gt;Do we have open tasks from last meeting?  
(17:10) &lt;tfr&gt;No open actions  
(17:10) &lt;tfr&gt;The project status report for OSGeo AGM 2022 is done, see issue https://github.com/deegree/deegree3/issues/1362  
(17:11) &lt;StephanR&gt;A new dependabot alert on deegree3 for org.postgresql:postgresql  
(17:11) &lt;StephanR&gt;Open Pull Request  
(17:12) &lt;tfr&gt;What are the topics for today?  
(17:12) &lt;tfr&gt;End of Life and end of community support: https://github.com/deegree/deegree3/issues/1365  
(17:12) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1364 - Upgrade of Jetty Maven plugin from 9.x to 10.x required  
(17:14) &lt;tfr&gt;Open PR for deegree and OGC API  
(17:14) &lt;tfr&gt;Anything else?  
(17:14) &lt;tfr&gt;Let's start with the proposal for the EOL for 3.4 - https://github.com/deegree/deegree3/issues/1365  
(17:19) - stenger quit (Quit: Client closed)  
(17:21) &lt;tfr&gt;https://github.com/deegree/deegree3/wiki/End-of-Life-and-Support-Matrix  
(17:21) &lt;StephanR&gt;An alternative may be a table like ubuntu to only inclide Version, Release, End of Regular (Support), End of Life  
(17:21) - stenger joined  
(17:21) &lt;StephanR&gt;Example of Ubuntu https://wiki.ubuntu.com/Releases  
(17:26) &lt;tfr&gt;ok, I will adaopt the example from ubuntu for deegree and add a proposal to the issue #1365  
(17:27) &lt;stenger&gt;+1  
(17:27) &lt;tfr&gt;and remove the column for "After EOL"  
(17:35) &lt;tfr&gt;+1  
(17:35) &lt;stenger&gt;+1  
(17:35) &lt;StephanR&gt;+1  
(17:35) &lt;tfr&gt;Let's continue with open PR   
(17:35) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1368  
(17:35) &lt;StephanR&gt;+1  
(17:37) &lt;stenger&gt;+1  
(17:37) &lt;tfr&gt;+1  
(17:37) &lt;StephanR&gt;merged  
(17:41) &lt;tfr&gt;new issue with list of PR to be back ported to 3.4 branch : https://github.com/deegree/deegree3/issues/1370  
(17:42) &lt;tfr&gt;Open PR with changes requested:  
(17:42) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1353  
(17:43) &lt;StephanR&gt;new api at https://github.com/deegree/deegree3/pull/1353/files#diff-ab5851fb85fcb95a35f101cb75ec14d49a928e687c879fb2fee7e50caa61effaR94-R97  
(17:45) &lt;stenger&gt;+1  
(17:45) &lt;tfr&gt;+1  
(17:47) &lt;StephanR&gt;+1 even if i do not see the requirement to add copy() to the interface  
(17:49) - jmckenna quit (Excess Flood)  
(17:49) - jmckenna joined  
(17:50) - jmckenna quit (Excess Flood)  
(17:50) - jmckenna joined  
(17:54) &lt;StephanR&gt;This introduces copy() from JTS interface https://github.com/deegree/deegree3/blob/main/deegree-core/deegree-core-geometry/src/main/java/org/deegree/geometry/points/Points.java#L61  
(18:01) &lt;StephanR&gt;merged  
(18:02) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1367  
(18:03) &lt;stenger&gt;+1  
(18:03) &lt;StephanR&gt;+1  
(18:03) &lt;tfr&gt;+1  
(18:04) &lt;StephanR&gt;merged  
(18:05) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1369  
(18:05) &lt;stenger&gt;+1  
(18:05) &lt;StephanR&gt;+1  
(18:06) &lt;tfr&gt;+1  
(18:06) &lt;StephanR&gt;merged  
(18:07) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1347  
(18:08) &lt;stenger&gt;+1  
(18:08) &lt;StephanR&gt;+1  
(18:08) &lt;tfr&gt;+1  
(18:08) &lt;StephanR&gt;merged  
(18:09) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1366  
(18:10) &lt;StephanR&gt;+1  
(18:10) &lt;tfr&gt;+1  
(18:10) &lt;stenger&gt;+1  
(18:10) &lt;StephanR&gt;merged  
(18:11) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1346  
(18:16) &lt;StephanR&gt;+1  
(18:16) &lt;stenger&gt;+1  
(18:17) &lt;tfr&gt;+1  
(18:18) &lt;StephanR&gt;merged  
(18:21) &lt;tfr&gt;Open PR for deegree OGC API Features  
(18:21) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pulls  
(18:21) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/44  
(18:30) &lt;stenger&gt;+1  
(18:30) &lt;StephanR&gt;+1  
(18:30) &lt;tfr&gt;+1  
(18:30) &lt;StephanR&gt;merged  
(18:30) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/36  
(18:30) &lt;tfr&gt;+1  
(18:31) &lt;StephanR&gt;+1  
(18:31) &lt;stenger&gt;+1  
(18:31) &lt;StephanR&gt;merged  
(18:31) &lt;tfr&gt;https://github.com/deegree/deegree-ogcapi/pull/42  
(18:32) &lt;StephanR&gt;+1  
(18:32) &lt;stenger&gt;+1  
(18:32) &lt;tfr&gt;+1  
(18:32) &lt;StephanR&gt;merged  
(18:33) &lt;tfr&gt;Next TMC meeting?  
(18:33) &lt;tfr&gt;in 2 weeks same time?  
(18:34) &lt;stenger&gt;+1  
(18:35) &lt;StephanR&gt;0 (i will be on vacation)  
(18:37) - stenger quit (Quit: Client closed)  
(18:38) - stenger joined  
(18:39) &lt;tfr&gt;2022-08-24, 17:00-18:00 CEST  
(18:40) &lt;stenger&gt;+1  
(18:42) &lt;tfr&gt;Thanks, see you in 2 weeks  
