# TMC Meeting Minutes 2021-12-01

(18:00) &lt;tfr42&gt;hi  
(18:00) - Zilz joined  
(18:01) &lt;StephanR&gt;Hi  
(18:03) &lt;tfr42&gt;hi. Reijer is abesent today  
(18:03) &lt;StephanR&gt;Voice Channel for today https://meet.google.com/xvx-iwpt-yrh  
(18:03) &lt;tfr42&gt;We are waiting for Dirk to reach the quorum  
(18:05) &lt;tfr42&gt;Ok, let's see what we have for today...  
(18:07) - stenger joined  
(18:07) &lt;stenger&gt;Hi  
(18:07) &lt;StephanR&gt;Voice Channel for today https://meet.google.com/xvx-iwpt-yrh  
(18:09) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20211117  
(18:10) &lt;tfr42&gt;Open tasks was to release v3.4.19  
(18:11) &lt;tfr42&gt;Release is published and available for download  
(18:12) &lt;tfr42&gt;Agenda for today?  
(18:12) &lt;tfr42&gt;Merge open PR  
(18:12) &lt;tfr42&gt;anything else?  
(18:16) &lt;StephanR&gt;Update on https://github.com/deegree/deegree3/issues/1124  
(18:17) &lt;tfr42&gt;Discussion about extended feature model in https://github.com/postgis/postgis-java/discussions/89  
(18:18) &lt;tfr42&gt;https://github.com/postgis/postgis-java/issues/54  
(18:21) &lt;tfr42&gt;Ok, then let's continue with open PR  
(18:21) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1216  
(18:23) &lt;tfr42&gt;Build is OK: https://buildserver.deegree.org/view/misc/job/deegree-3.4/job/pull-request/view/change-requests/job/PR-1216/  
(18:24) &lt;tfr42&gt;your votes  
(18:24) &lt;stenger&gt;+1  
(18:24) &lt;tfr42&gt;+1  
(18:24) &lt;StephanR&gt;+1  
(18:24) &lt;StephanR&gt;merged  
(18:24) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1127  
(18:25) &lt;tfr42&gt;Build is OK: https://buildserver.deegree.org/view/misc/job/deegree-3.4/job/pull-request/view/change-requests/job/PR-1227/  
(18:29) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/master/deegree-core/deegree-core-base/src/main/java/org/deegree/gml/GMLVersion.java  
(18:39) - Zilz quit (Quit: Client closed)  
(18:40) &lt;StephanR&gt;I think if the issue was with changeging the mimetype from text/xml major.minor.increment to application/gml+xml major.minor that could be handled afterwards  
(18:41) &lt;StephanR&gt;So it should be fine to vote for that request  
(18:41) &lt;stenger&gt;+1  
(18:42) &lt;tfr42&gt;+1  
(18:42) &lt;StephanR&gt;+1  
(18:42) &lt;StephanR&gt;merged  
(18:42) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1142  
(18:43) &lt;stenger&gt;+1  
(18:43) &lt;tfr42&gt;+1  
(18:45) &lt;StephanR&gt;+1  
(18:45) &lt;StephanR&gt;merged (squashed)  
(18:46) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1227  
(18:46) &lt;StephanR&gt;+1  
(18:46) &lt;tfr42&gt;+1  
(18:46) &lt;stenger&gt;+1  
(18:46) &lt;StephanR&gt;merged (squashed)  
(18:46) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1229  
(18:52) &lt;StephanR&gt;As discussed earlier, we should also squash this PR as well or are there any reasons to not squash it ?  
(18:53) &lt;tfr42&gt;No, no need to keep the commit history for this enhancement  
(18:53) &lt;StephanR&gt;+1 (as we already reviewd the contents and stated to integrate it at the last meeting)  
(18:53) &lt;tfr42&gt;+1  
(18:53) &lt;stenger&gt;+1  
(18:54) &lt;StephanR&gt;merged (squashed)  
(18:54) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1206  
(18:55) &lt;tfr42&gt;+1  
(18:55) &lt;tfr42&gt;stop we have a merge conflict  
(18:56) &lt;tfr42&gt;rebase required, propose to postpone it  
(18:58) &lt;StephanR&gt;My suggestion would be to merge #1206 with #1128 as they are both closely related.  
(18:59) &lt;stenger&gt;+1  
(18:59) &lt;tfr42&gt;+1  
(18:59) &lt;tfr42&gt;added comment to PR #1206  
(18:59) &lt;tfr42&gt;Next PR  
(18:59) &lt;StephanR&gt;+1 (thanks)  
(18:59) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1230  
(18:59) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1230  
(19:00) &lt;stenger&gt;+1  
(19:02) &lt;StephanR&gt;+1  
(19:02) &lt;tfr42&gt;+1  
(19:03) &lt;StephanR&gt;merged  
(19:04) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1221  
(19:06) &lt;stenger&gt;+1  
(19:06) &lt;tfr42&gt;User julianzz98  confirmed the contribution guidelines  
(19:06) &lt;StephanR&gt;https://sourceforge.net/p/deegree/mailman/message/37389065/  
(19:06) &lt;StephanR&gt;+1  
(19:07) &lt;tfr42&gt;+1  
(19:07) &lt;StephanR&gt;merged  
(19:07) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1125  
(19:07) &lt;tfr42&gt;+1  
(19:08) &lt;stenger&gt;+1  
(19:08) &lt;StephanR&gt;+1  
(19:08) &lt;StephanR&gt;merged  
(19:09) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1031  
(19:10) &lt;tfr42&gt;Build OK: https://buildserver.deegree.org/view/misc/job/deegree-3.4/job/pull-request/view/change-requests/job/PR-1031/76/  
(19:10) &lt;stenger&gt;+1  
(19:10) &lt;StephanR&gt;+1  
(19:10) &lt;tfr42&gt;+1  
(19:10) &lt;StephanR&gt;merged  
(19:11) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1141  
(19:11) &lt;stenger&gt;+1  
(19:11) &lt;tfr42&gt;Build OK: https://buildserver.deegree.org/view/misc/job/deegree-3.4/job/pull-request/view/change-requests/job/PR-1141/  
(19:12) &lt;StephanR&gt;+1  
(19:13) &lt;tfr42&gt;+1  
(19:13) &lt;StephanR&gt;merged  
(19:13) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1148  
(19:14) &lt;tfr42&gt;rebase activated  
(19:15) &lt;tfr42&gt;postponed to next tmc meeting  
(19:15) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1171  
(19:15) &lt;stenger&gt;+1  
(19:15) &lt;StephanR&gt;+1  
(19:16) &lt;tfr42&gt;+1  
(19:16) &lt;StephanR&gt;merged  
(19:17) &lt;tfr42&gt;Shall we prepare a release version 3.4.20?  
(19:17) &lt;StephanR&gt;+1  
(19:17) &lt;tfr42&gt;+1  
(19:17) &lt;stenger&gt;+1  
(19:18) &lt;tfr42&gt;Next TMC meeting, 15 Dec 2021, 1800 CET  
(19:18) &lt;tfr42&gt;+1  
(19:18) &lt;stenger&gt;+1  
(19:20) &lt;StephanR&gt;+1  
(19:20) &lt;tfr42&gt;That's it for today... thanks   
(19:20) &lt;tfr42&gt;bye  
(19:20) &lt;stenger&gt;bye  
(19:21) &lt;StephanR&gt;bye  
