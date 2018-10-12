# TMC Meeting Minutes 2018-10-12

(10:57) - Sie sind nun in #deegree  
(10:57) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(10:57) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(10:57) &lt;StephanR&gt;Hi  
(10:58) &lt;dstenger&gt;Hi  
(11:00) &lt;dstenger&gt;Voice channel: https://hangouts.google.com/call/MIK9au6E7qdS2SvDBK_WAAEI  
(11:03) - copierrj joined  
(11:03) &lt;copierrj&gt;hi  
(11:03) &lt;StephanR&gt;Hi  
(11:03) &lt;dstenger&gt;Voice channel: https://hangouts.google.com/call/MIK9au6E7qdS2SvDBK_WAAEI  
(11:03) &lt;dstenger&gt;Hi  
(11:04) - tfr42_ joined  
(11:04) &lt;tfr42_&gt;Hi  
(11:04) &lt;dstenger&gt;Somehow my microphone does not work but I can hear you.  
(11:04) - tfr42 quit (Ping timeout: 256 seconds)  
(11:04) &lt;dstenger&gt;Torsten will be here in a minute.  
(11:04) &lt;tfr42_&gt;@dstenger: Can you please post the hangout  
(11:05) &lt;dstenger&gt;Voice channel: https://hangouts.google.com/call/MIK9au6E7qdS2SvDBK_WAAEI  
(11:07) &lt;tfr42_&gt;What is on our agenda for today?  
(11:07) &lt;tfr42_&gt;Build on travis-ci  
(11:08) &lt;tfr42_&gt;Open PR  
(11:09) &lt;tfr42_&gt;Blocking is the failing build  
(11:09) &lt;tfr42_&gt;https://github.com/deegree/deegree3/pull/914  
(11:12) &lt;tfr42_&gt;current issue the NPE in the deegree-maven-plugin execution  
(11:12) &lt;tfr42_&gt; execute goal org.deegree:deegree-maven-plugin:2.0.1:attach-workspace (default-attach-workspace) on project deegree-workspace-compliance-tests: Could not create workspace zip artifact: null: NullPointerException -&gt;  
(11:16) &lt;StephanR&gt;https://github.com/deegree/deegree-maven-plugin/blob/master/src/main/java/org/deegree/maven/WorkspaceMojo.java#L136  
(11:20) &lt;tfr42_&gt;Local build completed successfully for "mvn install -Pintegration-tests -DskipTests=true -B -V"  
(11:21) &lt;tfr42_&gt;with PR #914  
(11:23) &lt;StephanR&gt;https://github.com/deegree/deegree-maven-plugin/blob/master/src/main/java/org/deegree/maven/WorkspaceMojo.java#L130-L134  
(11:23) &lt;StephanR&gt;https://github.com/deegree/deegree-maven-plugin/blob/2d96c86c2a98a0c492153d487d50cbf20c459150/src/main/java/org/deegree/maven/utils/ZipUtils.java#L91  
(11:24) &lt;StephanR&gt;Currently looking at: https://github.com/deegree/deegree-maven-plugin/blob/master/src/main/java/org/deegree/maven/WorkspaceMojo.java#L130-L132  
(11:30) - tfr42_ quit (Ping timeout: 256 seconds)  
(11:32) - tfr42 joined  
(11:33) &lt;copierrj&gt;https://github.com/deegree/deegree-maven-plugin/blob/master/src/main/java/org/deegree/maven/utils/ClasspathHelper.java#L72  
(11:37) &lt;dstenger&gt;root@8aa5a530272a:/deegree3/deegree-workspaces/deegree-workspace-compliance-tests# mvn install -Pintegration-tests -DskipTests=true -B -V -X  
(11:38) &lt;dstenger&gt;[ERROR] Failed to execute goal org.deegree:deegree-maven-plugin:2.0.1:attach-workspace (default-attach-workspace) on project deegree-workspace-compliance-tests: Could not create workspace zip artifact: null: NullPointerException -&gt; [Help 1] org.apache.maven.lifecycle.LifecycleExecutionException: Failed to execute goal org.deegree:deegree-maven-plugin:2.0.1:attach-workspace (default-attach-workspace) on project deegree-workspace-comp  
(11:38) &lt;dstenger&gt;Caused by: java.lang.NullPointerException at org.deegree.maven.utils.ZipUtils.zipJarDependencies(ZipUtils.java:92) at org.deegree.maven.WorkspaceMojo.execute(WorkspaceMojo.java:130) ... 22 more  
(11:40) &lt;dstenger&gt;docker run -it debian  
(11:45) &lt;tfr42&gt;https://github.com/deegree/deegree-maven-plugin/pull/10  
(11:46) &lt;tfr42&gt;+1  
(11:48) &lt;copierrj&gt;https://github.com/deegree/deegree-maven-plugin/pull/10  
(11:48) &lt;dstenger&gt;+1  
(11:48) &lt;copierrj&gt;https://github.com/deegree/deegree-maven-plugin/pull/11  
(11:48) &lt;copierrj&gt;+1  
(11:48) &lt;tfr42&gt;votes please  
(11:48) &lt;tfr42&gt;ü1  
(11:48) &lt;tfr42&gt;+1  
(11:48) &lt;dstenger&gt;+1  
(11:48) &lt;StephanR&gt;+1 (for both)  
(11:49) &lt;tfr42&gt;https://github.com/deegree/deegree-maven-plugin/pull/10 merged  
(11:49) &lt;tfr42&gt;snapshot build is running http://buildserver.deegree.org/view/All/job/deegree-maven-plugin/2291/  
(11:50) &lt;tfr42&gt;build completed succesfullly  
(11:50) &lt;tfr42&gt;running build for v 2.0.2  
(11:50) &lt;tfr42&gt;build is running  
(11:50) &lt;tfr42&gt;http://buildserver.deegree.org/view/All/job/deegree-maven-plugin/2292/  
(11:51) &lt;tfr42&gt;release is available  
(11:51) &lt;tfr42&gt;http://repo.deegree.org/content/repositories/releases/org/deegree/deegree-maven-plugin/2.0.2/  
(11:55) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/Java-SE-11-Support  
(11:55) &lt;tfr42&gt;next meeting  
(11:57) &lt;tfr42&gt;19 Oct 2018 11:12#  
(11:57) &lt;tfr42&gt;?  
(11:57) &lt;copierrj&gt;+1  
(11:57) &lt;tfr42&gt;+1  
(11:57) &lt;StephanR&gt;+1  
(11:57) &lt;dstenger&gt;+1  
(11:57) &lt;tfr42&gt;thanks  
