# TMC Meeting Minutes 2020-10-16

(11:02) - copierrj quit (Remote host closed the connection)  
(11:03) &lt;tfr42&gt;Hi  
(11:03) &lt;StephanR&gt;Hi  
(11:03) - copierrj joined  
(11:03) &lt;StephanR&gt;Video-Chat at https://meet.google.com/imv-gwyi-bvf  
(11:06) &lt;tfr42&gt;Ok, can we hear each other and are ready to start?  
(11:06) &lt;StephanR&gt;Log of the last TMC Meeting is https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20201002  
(11:08) &lt;StephanR&gt;Agenda for today:  
(11:08) &lt;StephanR&gt;- Buildserver  
(11:08) &lt;tfr42&gt;Failing build jobs  
(11:09) &lt;tfr42&gt;all due to the same root cause that GC overhead limit exceeded  
(11:12) &lt;tfr42&gt;any other issue or topic to discuss?  
(11:13) &lt;tfr42&gt;I would like to discuss to issues/PR  
(11:13) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/974  
(11:13) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1080  
(11:15) &lt;tfr42&gt;the new security alert about JUnit  
(11:15) &lt;StephanR&gt;automated pr for junit https://github.com/deegree/deegree3/pull/1089  
(11:42) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1080#issuecomment-709942905  
(11:46) &lt;StephanR&gt;i think thos is missing on the list: suppress empty collections in (database) serialization (=&gt; null) and warn about it  
(11:46) &lt;copierrj&gt;+1  
(11:56) &lt;tfr42&gt;+1  
(11:57) &lt;tfr42&gt;Then let's move to https://github.com/deegree/deegree3/pull/974  
(12:06) &lt;tfr42&gt;The PR will be updated to the latest version of the OGC schemas file  
(12:07) &lt;copierrj&gt;+1  
(12:07) &lt;tfr42&gt;Regarding the OoM Errors on the build server the idea is to upgrade the memory for the Server Hetzner EX41  
(12:08) &lt;tfr42&gt;Other solution is to use a jenkins agent on a remote system (virtual or cloud)  
(12:10) &lt;copierrj&gt;I like that solution a lot!  
(12:11) &lt;tfr42&gt;next meeting  
(12:12) &lt;tfr42&gt;2020-10-30 11-12  
(12:12) &lt;stenger&gt;+1  
(12:12) &lt;tfr42&gt;+1  
(12:12) &lt;copierrj&gt;+1  
(12:13) &lt;StephanR&gt;+0 (i can only provide the irc chatlog)  
(12:14) &lt;tfr42&gt;talk to you in 2 weeks  
(12:14) &lt;copierrj&gt;bye  
(12:14) &lt;StephanR&gt;bye  
(12:14) &lt;stenger&gt;bye  