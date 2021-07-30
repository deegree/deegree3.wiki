# TMC Infrastructure Meeting Minutes 2021-07-30

(10:59) - tfr42 joined  
(11:00) &lt;stenger&gt;Hi  
(11:01) &lt;tfr42&gt;HI  
(11:01) &lt;StephanR&gt;Hi  
(11:01) &lt;StephanR&gt;https://meet.google.com/ged-zsjm-cii  
(11:06) &lt;tfr42&gt;What is on our agenda for today?  
(11:09) &lt;tfr42&gt;PR for infrastructure update https://github.com/deegree/infrastructure/pull/21  
(11:09) - copierrj joined  
(11:09) &lt;stenger&gt;Hi  
(11:09) &lt;stenger&gt;https://meet.google.com/ged-zsjm-cii  
(11:10) &lt;tfr42&gt;https://github.com/deegree/infrastructure/pull/21  
(11:12) &lt;tfr42&gt;first PR for deegree-workspaces  
(11:12) &lt;tfr42&gt;https://github.com/deegree/deegree-workspaces/pull/1  
(11:13) &lt;stenger&gt;OGC API Features  
(11:14) &lt;stenger&gt;Pull Requests and general issues  
(11:14) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/911  
(11:15) &lt;tfr42&gt;Users have been asking for a new version of deegree containing PR with schema changes (aka 3.5/4.0)  
(11:16) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1120  
(11:21) &lt;tfr42&gt;Ok, let's start with https://github.com/deegree/deegree3/issues/1149  
(11:21) &lt;tfr42&gt;the move to libera chat is done  
(11:21) &lt;tfr42&gt;issue #1149 is closed  
(11:22) &lt;tfr42&gt;Next change of Jenkins version  
(11:22) &lt;tfr42&gt;https://github.com/deegree/infrastructure/pull/21  
(11:23) &lt;copierrj&gt;+1  
(11:23) &lt;stenger&gt;+1  
(11:23) &lt;tfr42&gt;+1  
(11:23) &lt;StephanR&gt;+  
(11:24) &lt;StephanR&gt;+1  
(11:24) &lt;StephanR&gt;merged  
(11:24) &lt;StephanR&gt;container is restarting  
(11:26) &lt;StephanR&gt;ERROR: for docker_jenkins_1  UnixHTTPConnectionPool(host='localhost', port=None): Read timed out. (read timeout=60)  
(11:26) &lt;StephanR&gt;ERROR: for jenkins  UnixHTTPConnectionPool(host='localhost', port=None): Read timed out. (read timeout=60)  
(11:26) &lt;StephanR&gt;ERROR: An HTTP request took too long to complete. Retry with --verbose to obtain debug information.  
(11:26) &lt;StephanR&gt;If you encounter this issue regularly because of slow network conditions, consider setting COMPOSE_HTTP_TIMEOUT to a higher value (current value:                                            60).  
(11:29) &lt;tfr42&gt;Jenkins upgrade seems to be OK  
(11:29) &lt;tfr42&gt;it shows Jenkins 2.289.2  
(11:29) &lt;tfr42&gt;which is expected version  
(11:37) &lt;StephanR&gt;https://www.jenkins.io/doc/upgrade-guide/2.277/  
(11:52) &lt;StephanR&gt;when checking for update, i noticed that the unatended updates are not running  
(11:52) &lt;StephanR&gt;should i update manually ?  
(11:52) &lt;StephanR&gt;+1  
(11:52) &lt;copierrj&gt;+1  
(11:52) &lt;tfr42&gt;+1  
(11:53) &lt;tfr42&gt;https://github.com/deegree/deegree-workspaces/pull/1  
(11:53) &lt;copierrj&gt;+1  
(11:53) &lt;tfr42&gt;the first PR for the new workspace repo  
(11:53) &lt;tfr42&gt;+1  
(11:54) &lt;StephanR&gt;+1  
(11:54) &lt;stenger&gt;+1  
(11:55) &lt;StephanR&gt;merged  
(11:57) &lt;StephanR&gt;FYI: system update without reboot is done  
(12:01) &lt;tfr42&gt;    restart: on-failure:5  
(12:02) &lt;StephanR&gt;https://docs.docker.com/compose/compose-file/compose-file-v3/#restart_policy  
(12:11) &lt;tfr42&gt;Next meeting  
(12:12) &lt;tfr42&gt;2021-08-13 11:00 CEST  
(12:12) &lt;tfr42&gt;Friday in two weeks  
(12:12) &lt;copierrj&gt;+1  
(12:13) &lt;stenger&gt;+1  
(12:13) &lt;StephanR&gt;+1  
(12:13) &lt;tfr42&gt;+1  
(12:15) - stenger quit (Quit: Client closed)  
(12:17) - copierrj quit (Quit: Client closed)  
