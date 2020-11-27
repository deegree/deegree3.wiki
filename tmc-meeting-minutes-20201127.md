# TMC Meeting Minutes 2020-11-27

(11:02) &lt;copierrj&gt;hi  
(11:02) &lt;StephanR&gt;Hi  
(11:02) &lt;StephanR&gt;https://meet.google.com/ieq-mfhq-gpp  
(11:03) &lt;tfr42&gt;hi  
(11:04) &lt;copierrj&gt;https://meet.google.com/ieq-mfhq-gpp  
(11:05) &lt;tfr42&gt;What is on our agenda for today?  
(11:05) &lt;tfr42&gt;The chat log from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20201113  
(11:07) - stenger joined  
(11:07) &lt;stenger&gt;Hi  
(11:08) &lt;StephanR&gt;https://meet.google.com/ieq-mfhq-gpp  
(11:11) &lt;tfr42&gt;Situation of current build on jenkins  
(11:12) &lt;tfr42&gt;merging all PR to resolve the current situation  
(11:12) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1099  
(11:12) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1097  
(11:12) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1098  
(11:13) &lt;tfr42&gt;merge all open PR with update dependencies  
(11:13) &lt;tfr42&gt;https://github.com/deegree/deegree3/pulls?q=is%3Apr+is%3Aopen+label%3Adependencies  
(11:15) &lt;tfr42&gt;other options to resolve the build issues  
(11:15) &lt;tfr42&gt;moving to a new hardware or infrastructure  
(11:15) &lt;tfr42&gt;get rid of the deegree maven plugin  
(11:16) &lt;tfr42&gt;and replace the built-in outdated integration tests by the official maintained OGC CITE tests with TEAM Engine  
(11:20) &lt;tfr42&gt;I do propose to merge https://github.com/deegree/deegree3/pull/1073  
(11:21) &lt;tfr42&gt;the PR removes the files added to the workspace by deegree maven plugin during integration tests  
(11:22) &lt;StephanR&gt;So votes for that PR  
(11:22) &lt;copierrj&gt;+1  
(11:22) &lt;StephanR&gt;+1  
(11:22) &lt;tfr42&gt;+1  
(11:23) &lt;tfr42&gt;is merged  
(11:23) &lt;tfr42&gt;and the build is running  
(11:24) &lt;tfr42&gt;http://buildserver.deegree.org/job/deegree3.4-pipeline/113/  
(11:25) &lt;StephanR&gt;The Repository is still fine in the location and was not deeleted (/home/jenkins/.m2/repository)  
(11:25) &lt;tfr42&gt;http://buildserver.deegree.org/view/All/job/deegree-3.4/job/pull-request/view/change-requests/job/PR-1097/ is scheduled  
(11:27) &lt;tfr42&gt;http://buildserver.deegree.org/view/All/job/deegree-3.4/job/pull-request/view/change-requests/job/PR-1099/ is scheduled  
(11:36) &lt;tfr42&gt;While the build is running I would like to discuss the topics how to continue with the deegree maven plugin and the integration tests  
(11:55) &lt;tfr42&gt;I do propose to remove the deegree maven plugin as soon as possible and to replace it by other maintained plugins if available.  
(11:56) &lt;tfr42&gt;as in issue https://github.com/deegree/deegree3/issues/963  
(11:56) &lt;tfr42&gt;and I propose to replace the integration tests by official OGC TEAM Engine and ETS  
(11:57) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/773  
(12:06) &lt;copierrj&gt;+100  
(12:10) &lt;tfr42&gt;+1  
(12:10) &lt;StephanR&gt;+1  
(12:11) &lt;copierrj&gt;next meeting 11 of December?  
(12:11) &lt;tfr42&gt;+1  
(12:11) &lt;stenger&gt;+1  
(12:11) &lt;copierrj&gt;11:00h  
(12:11) &lt;copierrj&gt;+1  
(12:12) &lt;StephanR&gt;+1  
(12:12) &lt;copierrj&gt;merge https://github.com/deegree/deegree3/pull/1099 asap?  
(12:12) &lt;copierrj&gt;when it works out OK  
(12:12) &lt;tfr42&gt;+1  
(12:13) &lt;StephanR&gt;+1 (when it works)  
(12:15) &lt;copierrj&gt;bye  