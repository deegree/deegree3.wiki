# TMC Meeting Minutes 2022-11-16

(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;tfr42[m]&gt;HI  
(17:02) &lt;stenger&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/ncg-bjgb-koj  
(17:04) - copierrj joined  
(17:04) &lt;copierrj&gt;hi  
(17:04) &lt;StephanR&gt;Hi  
(17:04) &lt;StephanR&gt;https://meet.google.com/ncg-bjgb-koj  
(17:04) &lt;tfr42[m]&gt;What do we have for our agenda today'  
(17:04) &lt;tfr42[m]&gt;s/`/?/  
(17:05) &lt;StephanR&gt;TMC-Chatlog: https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20221109  
(17:05) &lt;tfr42[m]&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20221102  
(17:07) &lt;StephanR&gt;Pull-Requests 1420, 1405, 1423 (if time 1421, 1410)  
(17:07) &lt;tfr42[m]&gt;Branch protection  
(17:08) &lt;tfr42[m]&gt;And deegree teams  
(17:08) &lt;tfr42[m]&gt;and organisation  
(17:09) &lt;tfr42[m]&gt;security bot for deegree3 and deegree-ogcapi  
(17:11) - tfr42 quit (Remote host closed the connection)  
(17:12) - tfr42 joined  
(17:13) &lt;tfr42[m]&gt;Let's start with the deegree teams and organisation  
(17:13) - copierrj quit (Quit: Client closed)  
(17:14) - copierrj joined  
(17:14) &lt;tfr42[m]&gt;I do propose to put deegree2-base, deegree2-desktop and deegree2-drm-admin to archive  
(17:15) &lt;stenger&gt;+1  
(17:15) &lt;copierrj&gt;+1  
(17:15) &lt;StephanR&gt;+1  
(17:15) &lt;tfr42[m]&gt;and remove these repos from the team "core"  
(17:15) &lt;julianzz[m]&gt;+1  
(17:15) &lt;tfr42[m]&gt;+1  
(17:15) &lt;stenger&gt;+1  
(17:15) &lt;StephanR&gt;+1  
(17:17) &lt;copierrj&gt;+1  
(17:19) - tfr42 quit (Remote host closed the connection)  
(17:19) - tfr42 joined  
(17:20) &lt;tfr42[m]&gt;I do propose to move all inactive contributors from the team "committers" to the team "contributors" keeping the same access level  
(17:20) &lt;copierrj&gt;+1  
(17:20) &lt;StephanR&gt;+1  
(17:20) &lt;julianzz[m]&gt;+1  
(17:20) &lt;stenger&gt;+1  
(17:25) &lt;tfr42[m]&gt;I do propose to grant "write" access to the team "committer" for the selected repos.  
(17:25) &lt;julianzz[m]&gt;+1  
(17:25) &lt;stenger&gt;+1  
(17:25) &lt;copierrj&gt;+1  
(17:28) - tfr42 quit (Read error: Connection reset by peer)  
(17:28) &lt;tfr42[m]&gt;we decided to set the permissions to "triage" for now. If more permissions are needed we can decide later to increase it to "write".  
(17:28) &lt;StephanR&gt;+1  
(17:28) &lt;stenger&gt;+1  
(17:28) &lt;copierrj&gt;+1  
(17:28) - tfr42 joined  
(17:30) &lt;tfr42[m]&gt;Ok, thanks  
(17:33) &lt;tfr42[m]&gt;I do propose to copy the https://github.com/deegree/deegree3/security/policy to https://github.com/deegree/deegree-ogcapi/security/policy  
(17:34) &lt;copierrj&gt;+1  
(17:34) &lt;StephanR&gt;+1  
(17:35) - tfr42 quit (Remote host closed the connection)  
(17:35) &lt;tfr42[m]&gt;Shall we activate Private vulnerability reporting for our repos?  
(17:35) &lt;copierrj&gt;+1 (yes)  
(17:35) &lt;StephanR&gt;+1  
(17:35) &lt;stenger&gt;+1  
(17:36) - tfr42 joined  
(17:37) &lt;tfr42[m]&gt;I will set this for the deegree3 and deegree-ogcapi repos  
(17:37) &lt;tfr42[m]&gt;Let's move on with PR  
(17:38) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1420  
(17:42) &lt;copierrj&gt;+1  
(17:42) &lt;StephanR&gt;+1  
(17:43) &lt;stenger&gt;+1  
(17:43) &lt;julianzz[m]&gt;+1  
(17:43) &lt;tfr42[m]&gt;+1  
(17:44) &lt;copierrj&gt;merged  
(17:44) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1405  
(17:47) - tfr42 quit (Remote host closed the connection)  
(17:48) - tfr42 joined  
(17:50) - tfr42 quit (Remote host closed the connection)  
(17:51) - tfr42 joined  
(17:51) &lt;copierrj&gt;+1  
(17:51) &lt;julianzz[m]&gt;+1  
(17:51) &lt;stenger&gt;+1  
(17:53) &lt;StephanR&gt;+1  
(17:53) &lt;tfr42[m]&gt;+1   
(17:53) &lt;copierrj&gt;merged  
(17:53) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1423  
(17:54) - tfr42 quit (Remote host closed the connection)  
(17:54) - tfr42 joined  
(17:56) - tfr42 quit (Remote host closed the connection)  
(17:56) &lt;copierrj&gt;needs rebase  
(17:57) - tfr42 joined  
(17:59) &lt;stenger&gt;+1  
(17:59) &lt;copierrj&gt;+1  
(17:59) &lt;tfr42[m]&gt;+1  
(17:59) &lt;StephanR&gt;+1  
(17:59) - tfr42 quit (Remote host closed the connection)  
(18:00) - tfr42 joined  
(18:00) &lt;copierrj&gt;merged  
(18:01) &lt;tfr42[m]&gt;I do propose to meet next week for a pull requests only meeting  
(18:01) &lt;tfr42[m]&gt;and in two weeks for a regular TMC meeting  
(18:01) &lt;copierrj&gt;23rd of november  
(18:01) &lt;tfr42[m]&gt;same time as usual  
(18:01) &lt;StephanR&gt;+1  
(18:01) &lt;copierrj&gt;17:00h  
(18:01) &lt;copierrj&gt;+1  
(18:01) &lt;tfr42[m]&gt;+1  
(18:01) &lt;julianzz[m]&gt;bye  
