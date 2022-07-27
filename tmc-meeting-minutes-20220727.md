# TMC Meeting Minutes 2022-07-27

(17:02) &lt;StephanR&gt;https://meet.google.com/wqs-zrxk-bhj  
(17:07) &lt;StephanR&gt;Meeting Minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220713  
(17:08) &lt;tfr42&gt;agenda for today:  
(17:08) &lt;tfr42&gt;no open tasks from last meeting  
(17:09) &lt;tfr42&gt;no infrastructure PR open  
(17:09) &lt;tfr42&gt;Open PRs for main project  
(17:09) &lt;tfr42&gt;Open PRs for ogc-api  
(17:09) &lt;StephanR&gt;no securty related issues  
(17:09) &lt;tfr42&gt;no open security issues  
(17:10) &lt;tfr42&gt;open issues for TMC  
(17:10) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1362 - Update project status for OSGeo AGM 2022  
(17:11) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1365 - Announcement for End of Community Support for deegree 3.4.x   
(17:11) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1363 - Enable Branch protection rules for main branch on this repo   
(17:12) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1364 - Upgrade of Jetty Maven plugin from 9.x to 10.x required  
(17:15) &lt;tfr42&gt;Let's start with issue #1363  
(17:16) &lt;StephanR&gt;Documentation is available at https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/managing-a-branch-protection-rule  
(17:19) &lt;StephanR&gt;But also exceptions for CI seem to be possible with " Allow specified actors to bypass required pull requests"  
(17:21) &lt;StephanR&gt;My proposal would be to protection at least "*-master" and "main"  
(17:23) &lt;tfr42&gt;I propose to start with "main" today and do the others later  
(17:23) &lt;stenger&gt;+1  
(17:23) &lt;StephanR&gt;+1  
(17:23) &lt;julianzz[m]&gt;+1  
(17:23) &lt;tfr42&gt;+1  
(17:29) &lt;tfr42&gt;protection rule created for main, see https://github.com/deegree/deegree3/settings/branches  
(17:31) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1365  
(17:42) &lt;tfr42&gt;I do propose to set the EOL date is 3 months after availibility of 3.5.0 release.   
(17:47) &lt;tfr42&gt;+1  
(17:47) &lt;stenger&gt;+1  
(17:48) &lt;julianzz[m]&gt;+1  
(17:48) &lt;StephanR&gt;+1 3 months should be enough  
(17:48) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1362  
(17:58) &lt;tfr42&gt;topics collected in issue #1362  
(17:58) &lt;tfr42&gt;Open PR https://github.com/deegree/deegree3/pull/1367  
(18:05) - stenger quit (Quit: Client closed)  
(18:15) &lt;StephanR&gt;org/deegree/geometry/utils/GeometryUtils  
(18:17) &lt;tfr42&gt;PR #1362 updated and added request for change  
(18:17) &lt;tfr42&gt;let's postpone the decision for now and wait for the updated PR  
(18:19) - stenger joined  
(18:19) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1180  
(18:19) &lt;stenger&gt;postponed  
(18:19) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1360  
(18:21) &lt;StephanR&gt;+1  
(18:21) &lt;stenger&gt;+1  
(18:21) &lt;tfr42&gt;+1  
(18:22) &lt;StephanR&gt;merged  
(18:23) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1345  
(18:26) &lt;stenger&gt;+1  
(18:27) &lt;tfr42&gt;+1  
(18:28) &lt;StephanR&gt;+1  
(18:28) &lt;StephanR&gt;merged  
(18:29) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1353  
(18:35) &lt;StephanR&gt;souce of copy requirement comes from implementation of jts interface in https://github.com/deegree/deegree3/blob/main/deegree-core/deegree-core-geometry/src/main/java/org/deegree/geometry/points/Points.java  
(18:42) &lt;tfr42&gt;PR updated, and added request for change  
(18:43) &lt;tfr42&gt;postponed for the time being  
(18:43) &lt;StephanR&gt;i added a remark to the pull request  
(18:44) &lt;tfr42&gt;good  
(18:44) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1359  
(18:44) &lt;tfr42&gt;+1  
(18:44) &lt;stenger&gt;+1  
(18:44) &lt;StephanR&gt;+1  
(18:44) &lt;StephanR&gt;merged  
(18:44) &lt;tfr42&gt;no need to do a 3.4 release today  
(18:45) &lt;tfr42&gt;3.5 still pending  
(18:45) &lt;tfr42&gt;next meeting:  
(18:45) &lt;tfr42&gt;10th of Aug 2022  
(18:45) &lt;tfr42&gt;1700 CEST  
(18:45) &lt;stenger&gt;+1  
(18:45) &lt;StephanR&gt;+1  
(18:45) &lt;tfr42&gt;+1  
(18:45) &lt;tfr42&gt;Ok, thanks and talk to you in 2 weeks  
