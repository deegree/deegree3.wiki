# TMC Infrastructure Meeting Minutes 2021-06-25

(11:01) &lt;stenger&gt;Hi  
(11:02) &lt;StephanR&gt;Hi  
(11:02) - tfr42 joined  
(11:02) &lt;tfr42&gt;Hi  
(11:02) &lt;StephanR&gt;Hi  
(11:02) &lt;StephanR&gt;https://meet.google.com/ryh-mtbb-kpf  
(11:06) - copierrj joined  
(11:06) &lt;copierrj&gt;hi  
(11:06) &lt;StephanR&gt;Hi  
(11:06) &lt;StephanR&gt;https://meet.google.com/ryh-mtbb-kpf  
(11:08) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1149  
(11:08) &lt;tfr42&gt;Issue regarding IRC  
(11:10) &lt;tfr42&gt;Let's collect the topics for our agenda  
(11:10) &lt;tfr42&gt;resource issues on our build server jenkins (build.deegree.org)  
(11:13) &lt;tfr42&gt;action items form last TMC meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20210611  
(11:13) &lt;tfr42&gt;- Publish deegree CITE workspace to deegree organisation  
(11:14) &lt;tfr42&gt;-  enabling the housekeeping script  
(11:15) &lt;tfr42&gt;- integration tests still fail on jenkins  
(11:16) &lt;tfr42&gt;Ok anything else?  
(11:16) &lt;tfr42&gt;of course PR if time remains at the end  
(11:16) &lt;tfr42&gt;Let's start with  
(11:16) &lt;tfr42&gt;Publish deegree CITE workspace to deegree organisation  
(11:17) &lt;tfr42&gt;we have now the two following repos under deegree  
(11:17) &lt;tfr42&gt;https://github.com/deegree/deegree-workspaces  
(11:17) &lt;tfr42&gt;https://github.com/deegree/deegree-workspaces-archived  
(11:20) &lt;PRIVATE:StephanR&gt;info #deegree  
(11:20) - ChanServ: Channel #deegree isn't registered.  
(11:26) &lt;tfr42&gt;we will re-orgnize the teams "contributors" and "committer" under https://github.com/orgs/deegree/teams  
(11:26) &lt;tfr42&gt;inactive committer will be moved to contributors  
(11:27) &lt;copierrj&gt;+1  
(11:27) &lt;StephanR&gt;+1  
(11:28) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/1150#issuecomment-868364502  
(11:30) &lt;tfr42&gt;The PR with the CITE workspace shall have a Maven POM file included to generate a ZIP or JAR file  
(11:34) &lt;stenger&gt;I will take care of providing the workspace.  
(11:34) &lt;tfr42&gt;+1  
(11:34) &lt;copierrj&gt;thx  
(11:34) &lt;StephanR&gt;thx  
(11:34) &lt;tfr42&gt;Next topic  
(11:34) &lt;tfr42&gt;resource issues on our build server jenkins (build.deegree.org)  
(11:36) &lt;tfr42&gt;https://buildserver.deegree.org/job/deegree-3.4-Corretto8/419/console  
(11:38) &lt;copierrj&gt;https://github.com/deegree/deegree3/blob/9a705f4428b4b92e510b41bfa6ac898cf517ba7c/Jenkinsfile#L11  
(11:42) &lt;tfr42&gt;https://github.com/deegree/deegree3/commit/8792e190dc440b4273585a32974a84fd3a652653  
(11:42) &lt;tfr42&gt;commit on master with increased memory for maven build from 3GB to 4GB  
(11:44) &lt;tfr42&gt;decrease the number of build executors from 4 to 2  
(11:46) &lt;tfr42&gt;settings are applied on https://buildserver.deegree.org/configure  
(11:46) &lt;tfr42&gt;and jobs are scheduled  
(11:47) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1149  
(11:47) &lt;StephanR&gt;Proposal to move from freenode to libera.chat  
(11:47) &lt;copierrj&gt;+1  
(11:47) &lt;stenger&gt;+1  
(11:48) &lt;StephanR&gt;+1  
(11:48) &lt;tfr42&gt;+1  
(11:48) &lt;StephanR&gt;Website: https://github.com/deegree/deegree.github.io/pull/3  
(11:48) &lt;copierrj&gt;+1  
(11:48) &lt;StephanR&gt;+1  
(11:49) &lt;stenger&gt;+1  
(11:49) &lt;tfr42&gt;+1  
(11:49) &lt;StephanR&gt;merged  
(11:49) &lt;StephanR&gt;Deegree repo https://github.com/deegree/deegree3/pull/1151  
(11:50) &lt;copierrj&gt;+1  
(11:50) &lt;stenger&gt;+1  
(11:50) &lt;StephanR&gt;+1  
(11:51) &lt;tfr42&gt;+1  
(11:51) &lt;StephanR&gt;merged  
(11:52) &lt;tfr42&gt;Then next meeting will take place on https://web.libera.chat/#deegree  
(11:52) &lt;copierrj&gt;+1  
(11:53) &lt;StephanR&gt;+1  
(11:53) &lt;tfr42&gt;I will write a short message to the mailing list pointing to the issue #1149 that we will use libera for upcomming meetings  
(11:53) &lt;StephanR&gt;thx  
(11:53) &lt;copierrj&gt;thx  
(11:54) &lt;tfr42&gt;next topic  
(11:54) &lt;tfr42&gt;"enabling the housekeeping script"  
(11:55) &lt;tfr42&gt;the script has been changed to the new file system structure on the new server  
(11:55) &lt;tfr42&gt;https://buildserver.deegree.org/view/misc/job/internal/job/wipeout_workspace_directories/  
(11:59) &lt;tfr42&gt;the very last action  
(11:59) &lt;tfr42&gt;PR  
(12:00) &lt;tfr42&gt;My proposal is PR https://github.com/deegree/deegree3/pull/1111  
(12:02) &lt;stenger&gt;+1  
(12:02) &lt;tfr42&gt;+1  
(12:05) &lt;tfr42&gt;revoke my approval  
(12:05) &lt;tfr42&gt;https://buildserver.deegree.org/blue/organizations/jenkins/deegree-3.4%2Fpull-request/detail/PR-1111/32/pipeline  
(12:05) &lt;tfr42&gt;the build get stuck at a very early stage due to maven internal issue  
(12:05) &lt;StephanR&gt;proposal to postpone until a build has been run w/o error  
(12:06) &lt;copierrj&gt;agreed  
(12:06) &lt;tfr42&gt;we have to re-start the job with a clean local maven repo  
(12:06) &lt;tfr42&gt;so postponed to next tmc meeting  
(12:08) &lt;copierrj&gt;next meeting 9th of July?  
(12:09) &lt;copierrj&gt;16th?  
(12:09) &lt;copierrj&gt;next meeting 16h of July 11:00h - 12:00h CES?  
(12:09) &lt;StephanR&gt;+1  
(12:09) &lt;tfr42&gt;+1  
(12:09) &lt;stenger&gt;0  
(12:09) &lt;tfr42&gt;and again we will meet on libera chat  
(12:09) &lt;copierrj&gt;+1  
(12:10) &lt;tfr42&gt;don't forget  
(12:10) &lt;tfr42&gt;thanks  
(12:10) &lt;tfr42&gt;bye  
(12:10) &lt;copierrj&gt;bye  
(12:10) &lt;stenger&gt;bye  
(12:10) &lt;StephanR&gt;bye  
