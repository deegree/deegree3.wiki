# TMC Meeting Minutes 2021-05-21

(11:00) &lt;StephanR&gt;Hi  
(11:01) &lt;tfriebe&gt;hi  
(11:02) &lt;StephanR&gt;https://meet.google.com/kme-iihe-own  
(11:02) &lt;stenger&gt;Hi  
(11:03) &lt;StephanR&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20210507  
(11:06) &lt;StephanR&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20210407  
(11:07) &lt;StephanR&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20210414  
(11:08) &lt;StephanR&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20210421  
(11:09) &lt;StephanR&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20210423  
(11:15) &lt;tfriebe&gt;Ok, thanks for the chat logs  
(11:16) &lt;tfriebe&gt;What is on our agenda for today  
(11:17) &lt;tfriebe&gt;Open Pull requests to apply changes required after server migration  
(11:18) &lt;tfriebe&gt;deegree has passed OGC compliance renewal process  
(11:18) &lt;tfriebe&gt;last open issues for server migration  
(11:19) &lt;tfriebe&gt;Anything else?  
(11:21) - copierrj joined  
(11:22) &lt;copierrj&gt;hi  
(11:22) &lt;StephanR&gt;Hi  
(11:22) &lt;StephanR&gt;https://meet.google.com/kme-iihe-own  
(11:22) &lt;tfriebe&gt;hi  
(11:24) &lt;tfriebe&gt;let's start with open issues in issue https://github.com/deegree/deegree3/issues/1130  
(11:26) &lt;tfriebe&gt;The entries for artefacts, drupal and drupal-test have been removed from DNS  
(11:28) &lt;StephanR&gt;The redirect stuff for nexus last meeting, was done in PR https://github.com/deegree/infrastructure/pull/19/files  
(11:28) &lt;tfriebe&gt;related issues https://github.com/deegree/deegree3/issues/554 and https://github.com/deegree/deegree3/issues/851 are closed  
(11:29) &lt;tfriebe&gt;I do propose to https://nexus.deegree.org shall forward to https://nexus3.deegree.org.  
(11:34) &lt;copierrj&gt;deegree users should use repo.deegree.org to obtain deegree artifact  
(11:34) &lt;copierrj&gt;technical dns names (nexus.deegree.org and nexus3.deegree.org) are to by used only for system administration purposes  
(11:35) &lt;copierrj&gt;incorrect usage of those technical dns entries should be make obvious to users by pointing them to the correct one (repo.deegree.org)  
(11:37) &lt;tfriebe&gt;+1 agreed  
(11:37) &lt;StephanR&gt;+1  
(11:37) &lt;StephanR&gt;i try to prepare a pr for next tmc meeting to prepare redirect for that  
(11:37) &lt;copierrj&gt;+1  
(11:38) &lt;stenger&gt;+1  
(11:38) &lt;tfriebe&gt;Pull requests to fix issues after server migration  
(11:39) &lt;tfriebe&gt;https://github.com/deegree/deegree3/pull/1143  
(11:39) &lt;tfriebe&gt;fixes duplicate port in HTTP and HTTPS requests  
(11:40) &lt;tfriebe&gt;only changes tests, no application code  
(11:40) &lt;copierrj&gt;+1  
(11:40) &lt;StephanR&gt;+1  
(11:40) &lt;tfriebe&gt;+1  
(11:40) &lt;stenger&gt;+1  
(11:41) &lt;tfriebe&gt;merged  
(11:42) &lt;tfriebe&gt;https://github.com/deegree/deegree3/pull/1137  
(11:42) &lt;copierrj&gt;context: https://github.com/deegree/deegree3/issues/1138  
(11:44) &lt;tfriebe&gt;#1137  
(11:45) &lt;tfriebe&gt;+1  
(11:45) &lt;copierrj&gt;+1  
(11:45) &lt;StephanR&gt;+1 #1137  
(11:46) &lt;stenger&gt;+1  
(11:46) &lt;tfriebe&gt;merge  
(11:47) &lt;tfriebe&gt;https://github.com/deegree/deegree3/pull/1144  
(11:47) &lt;tfriebe&gt;removes an outdated test of deegre CSW  
(11:49) &lt;copierrj&gt;+1  
(11:49) &lt;tfriebe&gt;+1  
(11:49) &lt;stenger&gt;+1  
(11:50) &lt;StephanR&gt;i think this should also be deleted https://github.com/deegree/deegree3/blob/master/deegree-tests/pom.xml#L131-L136  
(11:50) &lt;tfriebe&gt;your are right  
(11:50) &lt;tfriebe&gt;I will update the PR  
(11:51) &lt;tfriebe&gt;and resolve the merge conflict  
(11:51) &lt;StephanR&gt;+1 when the profile reference is also removed/merge conflict is resolved  
(11:53) &lt;StephanR&gt;Next Meeting 2021-06-11 11:00-12:00 CEST ?  
(11:53) &lt;stenger&gt;+1  
(11:53) &lt;StephanR&gt;+1  
(11:53) &lt;tfriebe&gt;+1  
(11:53) &lt;tfriebe&gt;I do propose to build a release version with the changes of today  
(11:54) &lt;copierrj&gt;+1  
(11:54) &lt;StephanR&gt;+1  
(11:54) &lt;stenger&gt;+1  
(11:54) &lt;tfriebe&gt;This is mainly to verify the release build on the new server  
(11:54) &lt;tfriebe&gt;+1  
(11:54) &lt;tfriebe&gt;OK  
(11:54) &lt;copierrj&gt;Let's scedule another meeting in case the build is still broken  
(11:54) &lt;copierrj&gt;schedule  
(11:59) &lt;tfriebe&gt;ok  
(12:00) &lt;tfriebe&gt;thanks  
(12:00) &lt;StephanR&gt;bye  
(12:00) &lt;copierrj&gt;see you next time, bye  
(12:00) &lt;stenger&gt;bye  
