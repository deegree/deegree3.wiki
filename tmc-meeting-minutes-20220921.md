# TMC Meeting Minutes 2022-09-21

(16:54) - You are now in #deegree  
(16:57) - copierrj joined  
(16:58) &lt;tfr42&gt;Hi  
(16:58) &lt;StephanR&gt;Hi  
(16:58) &lt;copierrj&gt;hi  
(16:58) &lt;StephanR&gt;https://meet.google.com/edv-opdk-pny  
(17:02) &lt;StephanR&gt;Notes from Last Meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220907  
(17:02) &lt;tfr42&gt;Any open tasks?  
(17:02) &lt;StephanR&gt;I think there are no leftovers  
(17:03) &lt;tfr42&gt;Ok, then what is on our agenda for today?  
(17:03) &lt;copierrj&gt;a single dependabot alert  
(17:04) &lt;copierrj&gt;no patch available yet unfortunately  
(17:04) &lt;StephanR&gt;- pull requests  
(17:04) &lt;tfr42&gt;anything else?  
(17:05) &lt;tfr42&gt;If not then let's start with PR for deegree webservices  
(17:07) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1271  
(17:11) &lt;copierrj&gt;found a reference to this package: com.sun.faces.renderkit  
(17:12) &lt;copierrj&gt;for class com.sun.faces.renderkit.SelectItemsIterator;  
(17:14) &lt;copierrj&gt;might be a future maintenance issue  
(17:15) &lt;copierrj&gt;not blocking currently because package is provided by a dependency (ie provided by the JDK)  
(17:16) - tfr42 quit (Remote host closed the connection)  
(17:17) - tfr42 joined  
(17:17) &lt;StephanR&gt;+1  
(17:17) &lt;copierrj&gt;+1  
(17:18) &lt;julianzz[m]&gt;+1  
(17:18) &lt;tfr42&gt;+1  
(17:18) &lt;copierrj&gt;merged  
(17:20) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1095  
(17:20) &lt;copierrj&gt;+1  
(17:21) &lt;tfr42&gt;+1  
(17:21) &lt;StephanR&gt;+1  
(17:21) &lt;julianzz[m]&gt;+1  
(17:21) &lt;copierrj&gt;merged  
(17:21) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1384  
(17:22) &lt;copierrj&gt;+1  
(17:22) &lt;StephanR&gt;+1  
(17:22) &lt;tfr42&gt;+1  
(17:22) &lt;copierrj&gt;merged  
(17:22) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1382  
(17:22) &lt;julianzz[m]&gt;+1  
(17:24) &lt;copierrj&gt;same fix, but for 3.5: https://github.com/deegree/deegree3/pull/1381  
(17:25) &lt;copierrj&gt;+1 (both PRs)  
(17:25) &lt;tfr42&gt;1+  
(17:25) &lt;julianzz[m]&gt;+1   
(17:25) &lt;StephanR&gt;+1 (not required to do an immediate release for 3.4)  
(17:26) &lt;copierrj&gt;merged  
(17:26) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1370  
(17:27) &lt;tfr42&gt;is listing all PR which need to be created for main-3.4  
(17:27) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1189  
(17:27) &lt;tfr42&gt;I do propose to create a new 3.4 release after these PR are merged.  
(17:28) &lt;StephanR&gt;i would suggest to close it as it does not contain anything  
(17:28) &lt;copierrj&gt;+1 (to close it)  
(17:29) &lt;tfr42&gt;+1   
(17:29) &lt;StephanR&gt;+1 to close  
(17:29) &lt;julianzz[m]&gt;close  
(17:29) &lt;copierrj&gt;merged  
(17:29) &lt;copierrj&gt;closed  
(17:29) &lt;copierrj&gt;not merged  
(17:30) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1037  
(17:31) &lt;StephanR&gt;+1  
(17:31) &lt;tfr42&gt;+1  
(17:31) &lt;copierrj&gt;+1  
(17:31) - tfr42 quit (Read error: Connection reset by peer)  
(17:31) &lt;julianzz[m]&gt;+1  
(17:32) &lt;copierrj&gt;merged  
(17:32) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1038  
(17:32) - tfr42 joined  
(17:33) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1038  
(17:34) &lt;tfr42&gt;+1  
(17:34) &lt;StephanR&gt;+1  
(17:34) &lt;tfr42&gt;+1  
(17:34) &lt;copierrj&gt;+1  
(17:34) &lt;copierrj&gt;merged  
(17:34) - tfr42 quit (Remote host closed the connection)  
(17:35) - tfr42 joined  
(17:35) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1040  
(17:36) &lt;StephanR&gt;+1  
(17:36) &lt;copierrj&gt;+1  
(17:36) &lt;tfr42&gt;+1  
(17:37) &lt;copierrj&gt;merged  
(17:37) - tfr42 quit (Read error: Connection reset by peer)  
(17:37) &lt;julianzz[m]&gt;+1  
(17:38) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1041  
(17:38) - tfr42 joined  
(17:38) &lt;copierrj&gt;+1  
(17:38) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1041  
(17:39) &lt;tfr42&gt;+1  
(17:39) &lt;StephanR&gt;+1  
(17:39) &lt;copierrj&gt;merged  
(17:39) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1190  
(17:40) &lt;copierrj&gt;+1  
(17:40) &lt;tfr42&gt;+1  
(17:41) &lt;StephanR&gt;+1  
(17:41) &lt;copierrj&gt;merged  
(17:42) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1389  
(17:43) &lt;StephanR&gt;+1  
(17:43) &lt;tfr42&gt;+1  
(17:43) &lt;copierrj&gt;+1  
(17:43) &lt;julianzz[m]&gt;+1  
(17:43) &lt;copierrj&gt;merged  
(17:44) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1385  
(17:46) &lt;copierrj&gt;+1  
(17:46) &lt;julianzz[m]&gt;+1  
(17:46) &lt;StephanR&gt;+1  
(17:47) &lt;tfr42&gt;+1  
(17:47) &lt;copierrj&gt;merged  
(17:52) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1392  
(17:52) &lt;tfr42&gt;New issue about warning from enforcer plugin https://github.com/deegree/deegree3/issues/1399  
(17:53) &lt;copierrj&gt;+1  
(17:53) &lt;StephanR&gt;+1  
(17:53) &lt;tfr42&gt;+1  
(17:54) &lt;copierrj&gt;merged  
(17:55) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1294  
(17:57) &lt;copierrj&gt;+1  
(17:57) &lt;StephanR&gt;+1  
(17:57) &lt;julianzz[m]&gt;+1  
(17:57) &lt;copierrj&gt;merged  
(17:57) &lt;tfr42&gt;+1  
(18:00) - tfr42 quit (Remote host closed the connection)  
(18:00) - tfr42 joined  
(18:00) &lt;tfr42&gt;Next meeting?  
(18:01) &lt;StephanR&gt;2022-10-05 17:00 ?  
(18:01) &lt;copierrj&gt;+1  
(18:01) &lt;StephanR&gt;+1  
(18:01) &lt;tfr42&gt;+1  
(18:01) &lt;copierrj&gt;bye  
(18:02) - copierrj quit (Quit: Client closed)  
(18:02) &lt;julianzz[m]&gt;bye  
(18:02) &lt;tfr42&gt;bye  
