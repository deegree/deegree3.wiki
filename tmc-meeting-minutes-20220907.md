# TMC Meeting Minutes 2022-09-07

(17:00) &lt;copierrj&gt;hi  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;tfr42&gt;hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/oqy-vjts-fzq  
(17:03) &lt;tfr42&gt;The chat log from the last TMC meeting: https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220824  
(17:04) &lt;tfr42&gt;Any open task from last meeting?  
(17:04) &lt;tfr42&gt;Can't see any. Right?  
(17:05) &lt;copierrj&gt;no left over issues imho  
(17:05) &lt;tfr42&gt;So, what is on our agenda for today?  
(17:05) &lt;tfr42&gt;PR for infrastructure  
(17:05) &lt;tfr42&gt;PR for deegree3  
(17:05) &lt;tfr42&gt;PR for ogcapi  
(17:06) &lt;StephanR&gt;No security alerts from github on deegree3 and deegree-ogcapi  
(17:06) &lt;tfr42&gt;Short discussion about issue https://github.com/deegree/deegree3/issues/1380  
(17:06) &lt;tfr42&gt;anything else to discuss or to talk about?  
(17:07) &lt;copierrj&gt;no  
(17:07) &lt;StephanR&gt;no  
(17:07) &lt;tfr42&gt;Ok, then let's start with https://github.com/deegree/deegree3/issues/1380  
(17:18) &lt;tfr42&gt;The TMC would like to have such change log but would like to avoid any additional manual labor to maintain it.  
(17:20) &lt;StephanR&gt;In addition it would also be nice to have explicit links in README.md and/or the Website to point to the actual Releases page on github.  
(17:20) &lt;StephanR&gt;It may would also make sense to create a CHANGELOG.md an also create there a reference as well.  
(17:21) &lt;tfr42&gt;Copied the comment to github  
(17:22) &lt;tfr42&gt;Let's continue with PR for infrastructure  
(17:22) &lt;tfr42&gt;Upgrading jenkins LTS minor bugfix version: https://github.com/deegree/infrastructure/pull/47  
(17:23) &lt;copierrj&gt;+1  
(17:24) &lt;StephanR&gt;+1  
(17:24) &lt;copierrj&gt;merged  
(17:25) &lt;tfr42&gt;Upgrade Nexus to 3.38.1: https://github.com/deegree/infrastructure/pull/46  
(17:25) &lt;copierrj&gt;+1  
(17:25) &lt;StephanR&gt;+1  
(17:25) &lt;tfr42&gt;+1  
(17:26) &lt;copierrj&gt;merged  
(17:26) &lt;StephanR&gt;running docker-compose up in the background ...  
(17:28) &lt;StephanR&gt;Jenkins is up now  
(17:29) &lt;StephanR&gt;Nexus is alread up again  
(17:30) &lt;tfr42&gt;seems to work   
(17:31) &lt;tfr42&gt;PR for deegree3  
(17:32) &lt;StephanR&gt;FYI i created an issue regarding the automated system package update on central  see https://github.com/deegree/infrastructure/issues/48  
(17:32) &lt;tfr42&gt;+1  
(17:32) &lt;tfr42&gt;thanks  
(17:32) &lt;tfr42&gt;Now PR for deegree3:  
(17:32) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1377  
(17:37) &lt;StephanR&gt;+1 (was originally planned to remove these)  
(17:37) &lt;tfr42&gt;+1  
(17:37) &lt;copierrj&gt;+1  
(17:37) &lt;julianzz[m]&gt;+1  
(17:38) &lt;copierrj&gt;merged  
(17:38) &lt;tfr42&gt;Next PR https://github.com/deegree/deegree3/pull/1379  
(17:38) &lt;StephanR&gt;+1  
(17:38) &lt;copierrj&gt;+1  
(17:40) &lt;tfr42&gt;+1  
(17:40) &lt;julianzz[m]&gt;+1  
(17:40) &lt;copierrj&gt;merged  
(17:40) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1373  
(17:41) &lt;StephanR&gt;+1  
(17:41) &lt;tfr42&gt;+1  
(17:41) &lt;copierrj&gt;+1  
(17:42) &lt;copierrj&gt;merged  
(17:42) &lt;julianzz[m]&gt;+1  
(17:42) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1372  
(17:43) &lt;copierrj&gt;+1  
(17:43) &lt;StephanR&gt;+1  
(17:43) &lt;julianzz[m]&gt;+1  
(17:43) &lt;tfr42&gt;+1  
(17:43) &lt;copierrj&gt;merged  
(17:43) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1372  
(17:43) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1371  
(17:43) &lt;StephanR&gt;+1  
(17:44) &lt;copierrj&gt;+1  
(17:44) &lt;julianzz[m]&gt;+1  
(17:44) &lt;tfr42&gt;+1  
(17:44) &lt;copierrj&gt;merged  
(17:46) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1121  
(17:48) &lt;copierrj&gt;+1  
(17:48) &lt;tfr42&gt;+1  
(17:48) &lt;StephanR&gt;+1  
(17:50) &lt;copierrj&gt;merged  
(17:50) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1135  
(17:54) &lt;copierrj&gt;0  
(17:54) &lt;StephanR&gt;+1  
(17:54) &lt;tfr42&gt;+1  
(17:54) &lt;julianzz[m]&gt;+1  
(17:54) &lt;copierrj&gt;merged  
(17:54) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1188  
(17:54) &lt;copierrj&gt;0  
(17:54) &lt;StephanR&gt;+1  
(17:54) &lt;tfr42&gt;+1  
(17:55) &lt;julianzz[m]&gt;+1  
(17:55) &lt;copierrj&gt;merged  
(17:56) &lt;tfr42&gt;can we close https://github.com/deegree/deegree3/issues/600  
(17:58) &lt;StephanR&gt;yes  
(17:58) &lt;tfr42&gt;it is closed with comment  
(17:58) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1191  
(18:00) &lt;copierrj&gt;+1  
(18:00) &lt;tfr42&gt;+1  
(18:00) &lt;StephanR&gt;+1  
(18:01) &lt;copierrj&gt;merged  
(18:01) &lt;julianzz[m]&gt;+1  
(18:02) &lt;julianzz[m]&gt;https://github.com/deegree/deegree-ogcapi/pull/47   
(18:03) &lt;StephanR&gt;https://github.com/deegree/deegree-ogcapi/pull/49  
(18:05) &lt;copierrj&gt;+1  
(18:06) &lt;StephanR&gt;+1 (to get it working again)  
(18:06) &lt;julianzz[m]&gt;+1  
(18:06) &lt;copierrj&gt;merged  
(18:06) &lt;StephanR&gt;https://github.com/deegree/deegree-ogcapi/pull/51  
(18:06) &lt;StephanR&gt;+1  
(18:06) &lt;copierrj&gt;+1  
(18:06) &lt;julianzz[m]&gt;+1  
(18:08) &lt;copierrj&gt;merged  
(18:09) &lt;tfr42&gt;related to PR #49 the issue created https://github.com/deegree/deegree-ogcapi/issues/53  
(18:09) &lt;tfr42&gt;Hey, we are below 40 open pull requests. Great work! Let's continue next time...  
(18:10) &lt;copierrj&gt;next meeting?  
(18:10) &lt;tfr42&gt;Next TMC meeting Wednesday in two weeks?  
(18:11) &lt;copierrj&gt;21st of september 17:00h CET  
(18:11) &lt;tfr42&gt;+1  
(18:11) &lt;copierrj&gt;+1  
(18:11) &lt;julianzz[m]&gt;+1  
(18:11) &lt;copierrj&gt;bye  
(18:11) &lt;julianzz[m]&gt;bye  
(18:11) &lt;StephanR&gt;bye  
