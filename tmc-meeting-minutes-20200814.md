# TMC Meeting Minutes 2020-08-14

(10:58) &lt;stenger&gt;Hi  
(11:02) - tfr42 joined  
(11:02) &lt;tfr42&gt;Hi  
(11:03) &lt;tfr42&gt;do we have a voice chat link already?  
(11:05) - copierrj joined  
(11:05) &lt;copierrj&gt;hi  
(11:06) &lt;stenger&gt;Hi  
(11:06) &lt;StephanR&gt;Hi  
(11:06) &lt;tfr42&gt;Today voice chat https://hangouts.google.com/call/a4eRnBkKDWWhg0mzE5AmACEI  
(11:07) &lt;tfr42&gt;Chat log from last TMC meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20200731  
(11:07) &lt;tfr42&gt;Any open actions?  
(11:09) &lt;tfr42&gt;The actions #1070, #1074, and #1075 are still in progress  
(11:10) &lt;tfr42&gt;All snapshots builds have passed integration tests  
(11:10) &lt;tfr42&gt;http://buildserver.deegree.org/view/All/job/deegree-3.4/job/pull-request/job/master/  
(11:10) &lt;tfr42&gt;http://buildserver.deegree.org/job/deegree-3.4-master/  
(11:11) &lt;tfr42&gt;The list of failing jobs is shorter than before http://buildserver.deegree.org/view/Failing%20Jobs/  
(11:11) &lt;tfr42&gt;But I haven't counted it in the past  
(11:12) &lt;tfr42&gt;Today we have 15 failing builds regarded to PR  
(11:13) &lt;tfr42&gt;plus 3 infrastructure (maven site, JDK 11 and travis reproducer)  
(11:14) &lt;tfr42&gt;I would propose to remove the build jobs http://buildserver.deegree.org/view/Failing%20Jobs/job/internal/job/travisci-build/  
(11:14) &lt;copierrj&gt;+1  
(11:15) &lt;StephanR&gt;Plugin for badge on jenkins: https://plugins.jenkins.io/embeddable-build-status/  
(11:18) &lt;StephanR&gt;+1 remove job travisci-build  
(11:18) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1079  
(11:24) &lt;tfr42&gt;https://github.com/deegree/deegree3/pulls?q=is%3Apr+is%3Aopen+status%3Afailure  
(11:24) &lt;tfr42&gt;19 PR are failing  
(11:30) &lt;tfr42&gt;Disable and remove GitHub workflow for the time being. Your votes please  
(11:31) &lt;copierrj&gt;+1  
(11:31) &lt;StephanR&gt;+1  
(11:31) &lt;stenger&gt;+1  
(11:31) &lt;tfr42&gt;+1  
(11:31) &lt;tfr42&gt;both actions added to #1079  
(11:31) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/734  
(11:35) &lt;stenger&gt;+1  
(11:35) &lt;tfr42&gt;+1  
(11:35) &lt;copierrj&gt;+1  
(11:35) &lt;StephanR&gt;+1  
(11:36) &lt;copierrj&gt;merged  
(11:36) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/921  
(11:37) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1043  
(11:38) &lt;copierrj&gt;lets vote on 921  
(11:38) &lt;stenger&gt;+1  
(11:38) &lt;copierrj&gt;+1  
(11:38) &lt;StephanR&gt;+1  
(11:39) &lt;tfr42&gt;+1  
(11:39) &lt;copierrj&gt;merged  
(11:40) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1078  
(11:41) &lt;copierrj&gt;+1  
(11:41) &lt;StephanR&gt;+1  
(11:41) &lt;stenger&gt;+1  
(11:41) &lt;tfr42&gt;+1  
(11:42) &lt;copierrj&gt;merged  
(11:43) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1056  
(11:46) &lt;copierrj&gt;+1  
(11:46) &lt;stenger&gt;+1  
(11:46) &lt;tfr42&gt;+1  
(11:46) &lt;StephanR&gt;+1  
(11:47) &lt;copierrj&gt;merged  
(11:47) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1057  
(11:48) &lt;copierrj&gt;+1  
(11:49) &lt;StephanR&gt;+1  
(11:49) &lt;stenger&gt;+1  
(11:51) &lt;tfr42&gt;+1  
(11:51) &lt;copierrj&gt;merged  
(11:52) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1058  
(11:55) &lt;tfr42&gt;+1  
(11:55) &lt;stenger&gt;+1  
(11:55) &lt;copierrj&gt;+1  
(11:55) &lt;StephanR&gt;+1  
(11:55) &lt;copierrj&gt;merged  
(11:56) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1067  
(12:10) &lt;tfr42&gt;-1 let's postpone decision  
(12:13) &lt;StephanR&gt;-1 postpone for now  
(12:13) &lt;copierrj&gt;-1  
(12:15) &lt;copierrj&gt;next meeting 11th of september?  
(12:15) &lt;copierrj&gt;+1  
(12:15) &lt;stenger&gt;+1  
(12:15) &lt;StephanR&gt;+1  
(12:15) &lt;tfr42&gt;+1  
(12:15) &lt;copierrj&gt;11:00h CET  
(12:15) &lt;tfr42&gt;Release build for 3.4.12 will be scheduled  
(12:16) &lt;copierrj&gt;bye  
(12:17) - stenger quit (Remote host closed the connection)  
