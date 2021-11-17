# TMC Meeting Minutes 2021-11-17

(18:01) - You are now in #deegree  
(18:01) &lt;StephanR&gt;Hi  
(18:01) &lt;tfr42&gt;Hi   
(18:01) &lt;copierrj&gt;hi  
(18:02) &lt;tfr42&gt;Do we have a voice channel already open?  
(18:02) &lt;copierrj&gt;don't think so  
(18:02) &lt;StephanR&gt;https://meet.google.com/yqb-putv-ivc  
(18:03) &lt;tfr42&gt;What is on our agenda for today?  
(18:03) &lt;tfr42&gt;Publishing of release version 3.4.18  
(18:03) &lt;tfr42&gt;Important PR to merge  
(18:04) &lt;tfr42&gt;Any open issue or action from last TMC meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20211103  
(18:07) &lt;stenger&gt;Oracle dependency is missing in Nexus (https://github.com/deegree/deegree3/pull/1206)  
(18:08) &lt;tfr42&gt;Installation of OpenJDK 17 Temurin on Jenkins Build server  
(18:09) &lt;StephanR&gt;Infrastructure download workaround  
(18:09) &lt;tfr42&gt;Current status of rel.ver. 3.4.18  
(18:11) &lt;tfr42&gt;Build completed and docker image have been pushed already   
(18:12) &lt;tfr42&gt;The new images used Eclipse Temurin OpenJDK 8  
(18:12) &lt;tfr42&gt;The workspace Utah is missing data and we have to merge PR https://github.com/deegree/deegree3/pull/1213  
(18:14) &lt;StephanR&gt;Infrastructure PR https://github.com/deegree/infrastructure/pull/29  
(18:16) &lt;copierrj&gt;vote on intrastructure PR 29  
(18:16) &lt;copierrj&gt;+1  
(18:16) &lt;tfr42&gt;+1  
(18:16) &lt;StephanR&gt;+1  
(18:16) &lt;stenger&gt;+1  
(18:16) &lt;tfr42&gt;merged  
(18:17) &lt;tfr42&gt;vote for PR https://github.com/deegree/deegree3/pull/1213  
(18:17) &lt;copierrj&gt;+1  
(18:17) &lt;tfr42&gt;+1  
(18:17) &lt;StephanR&gt;+1  
(18:18) &lt;stenger&gt;+1  
(18:18) &lt;tfr42&gt;merged  
(18:18) &lt;stenger&gt;PR https://github.com/deegree/deegree3/pull/1214  
(18:24) &lt;tfr42&gt;Next version will include the data files for the utah workspace again  
(18:27) &lt;tfr42&gt;The upgrade of the demo instances and workspaces to version 3.4.18 require some more manual work, see https://github.com/deegree/infrastructure/issues/24  
(18:31) &lt;StephanR&gt;Local deegree 3.4.16/17/18 works now on a docker instance  
(18:32) &lt;stenger&gt;New issue for migrating workspaces: https://github.com/deegree/deegree3/issues/1228  
(18:33) &lt;tfr42&gt;Ok, then we don't have any blocking issue and we can publish v3.4.18 to the website  
(18:34) &lt;tfr42&gt;Jenkins is now using OpenJDK temurin for building deegree  
(18:35) &lt;stenger&gt;PR https://github.com/deegree/deegree3/pull/1214  
(18:35) &lt;copierrj&gt;+1  
(18:35) &lt;StephanR&gt;+1  
(18:35) &lt;stenger&gt;+1  
(18:36) &lt;tfr42&gt;+1  
(18:36) &lt;StephanR&gt;merged  
(18:36) &lt;stenger&gt;PR https://github.com/deegree/deegree-workspaces/pull/7  
(18:37) &lt;stenger&gt;+1  
(18:37) &lt;copierrj&gt;+1  
(18:37) &lt;StephanR&gt;+1  
(18:37) &lt;tfr42&gt;+1  
(18:37) &lt;StephanR&gt;merged  
(18:38) &lt;stenger&gt;PR https://github.com/deegree/deegree3/pull/1147  
(18:39) &lt;copierrj&gt;+1  
(18:39) &lt;stenger&gt;+1  
(18:39) &lt;StephanR&gt;+1  
(18:39) &lt;tfr42&gt;+1  
(18:39) &lt;StephanR&gt;merged  
(18:39) &lt;stenger&gt;PR https://github.com/deegree/deegree3/pull/1216  
(18:40) &lt;StephanR&gt;https://buildserver.deegree.org/blue/organizations/jenkins/deegree-3.4%2Fpull-request/activity?branch=PR-1216  
(18:53) &lt;copierrj&gt;let's vote on https://github.com/deegree/deegree3/pull/1226  
(18:53) &lt;stenger&gt;+1  
(18:53) &lt;copierrj&gt;+1  
(18:53) &lt;tfr42&gt;+1  
(18:53) &lt;StephanR&gt;https://buildserver.deegree.org/blue/organizations/jenkins/deegree-3.4%2Fpull-request/detail/PR-1226/2/pipeline pipeline was good  
(18:53) &lt;StephanR&gt;+1  
(18:53) &lt;StephanR&gt;merged  
(18:54) &lt;StephanR&gt;#1226 also included https://github.com/deegree/deegree3/pull/1218  
(18:54) &lt;stenger&gt;PR https://github.com/deegree/deegree3/pull/1220  
(18:55) &lt;copierrj&gt;+1  
(18:55) &lt;stenger&gt;+1  
(18:55) &lt;StephanR&gt;+1  
(18:55) &lt;tfr42&gt;+1  
(18:56) &lt;StephanR&gt;https://buildserver.deegree.org/blue/organizations/jenkins/deegree-3.4%2Fpull-request/detail/PR-1220/3/pipeline was good as well  
(18:56) &lt;StephanR&gt;merged #1220  
(18:56) &lt;copierrj&gt;proposal: every change that increases protocol strictness should use the 'strict' toggle of the service  
(18:57) &lt;copierrj&gt;PRs that omit usage of this toggle should be ammended before we can merge them  
(18:57) &lt;stenger&gt;+1  
(18:57) &lt;StephanR&gt;+1  
(18:57) &lt;copierrj&gt;+1  
(18:57) &lt;tfr42&gt;+1  
(19:00) &lt;stenger&gt;PR https://github.com/deegree/deegree3/pull/1219  
(19:02) &lt;copierrj&gt;+1  
(19:02) &lt;stenger&gt;+1  
(19:08) &lt;StephanR&gt;+1  
(19:08) &lt;tfr42&gt;+1  
(19:08) &lt;StephanR&gt;merged #1219  
(19:24) &lt;tfr42&gt;shall we release 3.4.19?   
(19:24) &lt;stenger&gt;+1  
(19:24) &lt;tfr42&gt;+1  
(19:24) &lt;StephanR&gt;+1  
(19:24) &lt;copierrj&gt;+1  
(19:24) &lt;tfr42&gt;Ok, then I will start the release process  
(19:26) &lt;tfr42&gt;Next meeting?  
(19:26) &lt;StephanR&gt;2021-12-01 18:00-19:00 ?  
(19:26) &lt;stenger&gt;+1  
(19:26) &lt;copierrj&gt;+1  
(19:26) &lt;StephanR&gt;+1  
(19:26) &lt;tfr42&gt;+1  
(19:29) &lt;copierrj&gt;bye  
(19:29) &lt;tfr42&gt;bye bye  
(19:29) - copierrj quit (Quit: Client closed)  
