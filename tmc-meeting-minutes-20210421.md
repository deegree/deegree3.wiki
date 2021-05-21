# TMC Infrastructure Meeting Minutes 2021-04-21

(18:03) &lt;copierrj&gt;hi  
(18:03) &lt;StephanR&gt;Ho  
(18:03) &lt;StephanR&gt;https://meet.google.com/dcp-ejyx-aya  
(18:13) - tfr42 joined  
(18:13) &lt;tfr42&gt;hi  
(18:14) &lt;StephanR&gt;Hi  
(18:14) &lt;StephanR&gt;https://meet.google.com/dcp-ejyx-aya  
(18:32) &lt;StephanR&gt;https://github.com/jenkinsci/docker  
(18:46) &lt;StephanR&gt;ssh root@deployserver 'echo "$(ssh-keyscan -t rsa,dsa bitbucket.org)" &gt;&gt; /root/.ssh/known_hosts'  
(18:46) &lt;StephanR&gt;ssh root@deployserver 'echo "$(ssh-keyscan -t rsa,dsa github.com)" &gt;&gt; /root/.ssh/known_hosts  
(19:10) &lt;StephanR&gt;git ls-remote -h git@github.com:deegree/deegree3.git HEAD  
(19:10) &lt;StephanR&gt;git@github.com: Permission denied (publickey).  
(19:35) &lt;copierrj&gt;https://docs.docker.com/compose/compose-file/compose-file-v3/#extra_hosts  
(20:03) &lt;StephanR&gt;https://docs.docker.com/compose/compose-file/compose-file-v3/#domainname-hostname-ipc-mac_address-privileged-read_only-shm_size-stdin_open-tty-user-working_dir  
(20:17) &lt;tfr42&gt;https://github.com/deegree/infrastructure/pull/14  
(20:18) &lt;StephanR&gt;+1  
(20:18) &lt;copierrj&gt;+1  
(20:19) &lt;tfr42&gt;+1  
(20:19) &lt;StephanR&gt;merged  
(20:38) &lt;copierrj&gt;bye  
(20:38) - copierrj quit (Quit: Connection closed)  
(20:39) &lt;StephanR&gt;bye  
