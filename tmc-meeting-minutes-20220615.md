# TMC Meeting Minutes 2022-06-15

(16:02) &lt;stenger&gt;Hi  
(16:02) &lt;stenger&gt;Hi  
(16:02) &lt;StephanR&gt;Hi  
(16:02) &lt;StephanR&gt;https://meet.google.com/ztq-ahqw-ctc  
(16:05) &lt;StephanR&gt;Meeting Minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220601  
(16:07) &lt;tfr42&gt;Infrastructure issues  
(16:07) &lt;StephanR&gt;Dependabot alerts  
(16:07) - stenger quit (Quit: Client closed)  
(16:07) &lt;tfr42&gt;https://github.com/deegree/infrastructure/pulls  
(16:09) - stenger joined  
(16:09) &lt;tfr42&gt;Open Pull Requests   
(16:09) &lt;tfr42&gt;Documentation of changes required for upgrading to deegree 3.5  
(16:09) &lt;tfr42&gt;as in wiki page https://github.com/deegree/deegree3/wiki/Upgrading-deegree-webservices  
(16:12) &lt;copierrj&gt;suggestion: add link to https://commons.apache.org/proper/commons-dbcp/configuration.html  
(16:14) &lt;tfr42&gt;Shall we continue to collect all required changes to the configuration into that wiki page?  
(16:14) &lt;copierrj&gt;+1  
(16:14) &lt;StephanR&gt;+1  
(16:14) &lt;tfr42&gt;+1  
(16:14) &lt;stenger&gt;+1  
(16:15) &lt;tfr42&gt;Let's continue with the PR to upgrade the infrastructure  
(16:15) &lt;tfr42&gt;Upgrade of Jenkins CI https://github.com/deegree/infrastructure/pull/37  
(16:16) &lt;tfr42&gt;https://www.jenkins.io/doc/upgrade-guide/  
(16:17) &lt;tfr42&gt;we start from Version Jenkins 2.289.2  
(16:22) &lt;stenger&gt;+1  
(16:22) &lt;tfr42&gt;+1  
(16:22) &lt;copierrj&gt;+1  
(16:22) &lt;StephanR&gt;+1  
(16:23) &lt;tfr42&gt;Upgrade Nexus  
(16:23) &lt;tfr42&gt;https://github.com/deegree/infrastructure/pull/38  
(16:25) &lt;tfr42&gt;we are at Nexus Version OSS 3.30.0-01  
(16:27) &lt;copierrj&gt;+1  
(16:27) &lt;stenger&gt;+1  
(16:27) &lt;StephanR&gt;+1  
(16:29) &lt;tfr42&gt;+1  
(16:30) &lt;copierrj&gt;merged  
(16:31) &lt;tfr42&gt;Nexus repo is going down ...   
(16:31) &lt;tfr42&gt;... and will start soon  
(16:33) &lt;StephanR&gt;Nexus is up again  
(16:36) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1344 for deegrew webservices  
(16:36) &lt;tfr42&gt;and  
(16:36) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/37 for deegree OGC API  
(16:37) &lt;stenger&gt;+1  
(16:37) &lt;copierrj&gt;+1  
(16:37) &lt;tfr42&gt;+1  
(16:37) &lt;StephanR&gt;+1  
(16:37) &lt;copierrj&gt;both merged  
(16:40) &lt;copierrj&gt;https://github.com/deegree/deegree-workspaces/pull/11  
(16:40) &lt;stenger&gt;+1  
(16:40) &lt;copierrj&gt;+1  
(16:40) &lt;tfr42&gt;+1  
(16:40) &lt;StephanR&gt;+1  
(16:40) &lt;copierrj&gt;merged  
(16:41) &lt;copierrj&gt;https://github.com/deegree/deegree-workspaces/pull/10  
(16:42) &lt;tfr42&gt;+1  
(16:42) &lt;StephanR&gt;+1  
(16:42) &lt;copierrj&gt;+1  
(16:42) &lt;stenger&gt;+1  
(16:43) &lt;copierrj&gt;merged  
(16:44) &lt;copierrj&gt;https://github.com/deegree/deegree-workspaces/pull/5  
(16:45) &lt;copierrj&gt;we discussed this PR previously and decided that this workspace is obsolete  
(16:45) &lt;copierrj&gt;proposal: close this PR  
(16:45) &lt;tfr42&gt;I do agree to close it  
(16:45) &lt;tfr42&gt;+1  
(16:45) &lt;copierrj&gt;+1  
(16:45) &lt;stenger&gt;+1  
(16:45) &lt;StephanR&gt;+1  
(16:46) &lt;copierrj&gt;closed  
(16:47) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/941  
(16:48) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1164  
(16:48) &lt;tfr42&gt;which includes also https://github.com/deegree/deegree3/pull/1161  
(16:48) &lt;tfr42&gt;and https://github.com/deegree/deegree3/pull/1163  
(16:49) &lt;tfr42&gt;and https://github.com/deegree/deegree3/pull/1162  
(16:50) &lt;StephanR&gt;in #1164 the copyright headers are missing on some of the source files  
(16:54) &lt;stenger&gt;+1  
(16:55) &lt;copierrj&gt;+1  
(16:55) &lt;StephanR&gt;+1  
(16:55) &lt;tfr42&gt;+1  
(16:55) &lt;tfr42&gt;the issue for the license headers is https://github.com/deegree/deegree3/issues/1348  
(16:55) &lt;copierrj&gt;merged  
(16:56) &lt;copierrj&gt;PRs 1163 and 1151 and 941 are still open  
(17:03) &lt;copierrj&gt;suggestion for comment: PR #1164 is merged. Please check manually if there are any more remaining changes in this PR that still needs merging.  
(17:03) &lt;stenger&gt;+1  
(17:03) &lt;StephanR&gt;+1  
(17:04) &lt;tfr42&gt;+1  
(17:04) &lt;copierrj&gt;+1  
(17:04) &lt;tfr42&gt;label added "contributor review" to github  
(17:06) &lt;tfr42&gt;next TMC meeting  
(17:06) &lt;copierrj&gt;Next TMC meeting: 2022-06-29 17:00h-18:00h CET  
(17:06) &lt;copierrj&gt;?  
(17:06) &lt;tfr42&gt;+1  
(17:06) &lt;copierrj&gt;+1  
(17:06) &lt;StephanR&gt;+1  
(17:06) &lt;stenger&gt;+1  
(17:09) &lt;copierrj&gt;bye  
(17:09) &lt;tfr42&gt;bye  
