# TMC Meeting Minutes 2020-03-06

(11:02) &lt;tfr42&gt;Hi  
(11:02) &lt;StephanR&gt;Hi  
(11:03) - copierrj joined  
(11:03) &lt;copierrj&gt;hi  
(11:03) &lt;tfr42&gt;Hi!  
(11:03) &lt;StephanR&gt;Hi  
(11:03) &lt;tfr42&gt;Todays voice chat is https://hangouts.google.com/call/FIzSLtGKVYVvEf2CXZBxAEEI  
(11:04) &lt;tfr42&gt;What is on the agenda?  
(11:04) &lt;copierrj&gt;agenda?  
(11:04) &lt;tfr42&gt;Issue https://github.com/deegree/deegree3/issues/1033 and current results  
(11:06) &lt;tfr42&gt;Current status of CI  
(11:06) &lt;tfr42&gt;and if time remains open PR  
(11:06) &lt;tfr42&gt;Ok, then let's start with https://github.com/deegree/deegree3/issues/1033  
(11:10) &lt;tfr42&gt;The findings are documented in the last comment  
(11:14) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1033#issuecomment-590834724  
(11:27) &lt;tfr42&gt;I do propose to downgrade to JTS 1.15.0 for now, open an issue to get the Clipper resolved soon and to upgrade to JTS 1.16.1  
(11:28) &lt;copierrj&gt;Agreed  
(11:28) &lt;stenger&gt;+1  
(11:28) &lt;copierrj&gt;commit that introduced this version: https://github.com/deegree/deegree3/commit/e4fb9bc44dba18fb118b54aa7007385f942e431e  
(11:29) &lt;StephanR&gt;And the PR was https://github.com/deegree/deegree3/pull/949  
(11:30) &lt;StephanR&gt;+1  
(11:32) &lt;tfr42&gt;+1  
(11:41) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/494  
(11:44) &lt;copierrj&gt;https://github.com/deegree/deegree3/tree/master/deegree-core/deegree-core-rendering-2d/src/main/java/org/deegree/rendering/r2d/strokes  
(11:45) &lt;tfr42&gt;PR to downgrade JTS https://github.com/deegree/deegree3/pull/1045  
(11:47) &lt;stenger&gt;+1  
(11:47) &lt;copierrj&gt;+1  
(11:47) &lt;StephanR&gt;+1  
(11:47) &lt;tfr42&gt;+1  
(11:47) &lt;tfr42&gt;#1045 is merged  
(11:49) &lt;StephanR&gt;A possible approach to correct the clipper would be to adjust the treatment of the orientation of the geometries so that the orientation of the original geometry corresponds to that of the clipped one.  
(11:50) &lt;tfr42&gt;I will add the findings about ShapeReader and QGIS unable to reade teh SHAPE files to #1033  
(11:52) &lt;tfr42&gt;next topic - current status of CI  
(11:53) &lt;tfr42&gt;http://buildserver.deegree.org/view/Pull%20Requests/  
(11:54) &lt;tfr42&gt;Thats stil the error: org.apache.maven.surefire.booter.SurefireBooterForkException: ExecutionException The forked VM terminated without properly saying goodbye. VM crash or System.exit called?  
(11:58) &lt;copierrj&gt;jvm params:  -Djava.awt.headless=true -Xmx2048m -Xss2048k  
(12:00) &lt;StephanR&gt;java -XX:+PrintFlagsFinal -version | grep -i stack  
(12:00) &lt;StephanR&gt;java -Xss2048k -XX:+PrintFlagsFinal -version | grep -i stack  
(12:01) &lt;StephanR&gt;C:\Users\sr&gt;java -XX:+PrintFlagsFinal -version | grep -i stack  
(12:01) &lt;StephanR&gt;     intx CompilerThreadStackSize                   = 0                                   {pd product}  
(12:01) &lt;StephanR&gt;    uintx GCDrainStackTargetSize                    = 64                                  {product}  
(12:01) &lt;StephanR&gt;     bool JavaMonitorsInStackTrace                  = true                                {product}  
(12:01) &lt;StephanR&gt;    uintx MarkStackSize                             = 4194304                             {product}  
(12:01) &lt;StephanR&gt;    uintx MarkStackSizeMax                          = 536870912                           {product}  
(12:01) &lt;StephanR&gt;     intx MaxJavaStackTraceDepth                    = 1024                                {product}  
(12:01) &lt;StephanR&gt;     bool OmitStackTraceInFastThrow                 = true                                {product}  
(12:01) &lt;StephanR&gt;     intx OnStackReplacePercentage                  = 140                                 {pd product}  
(12:01) &lt;StephanR&gt;     intx StackRedPages                             = 1                                   {pd product}  
(12:01) &lt;StephanR&gt;     intx StackShadowPages                          = 6                                   {pd product}  
(12:01) &lt;StephanR&gt;     bool StackTraceInThrowable                     = true                                {product}  
(12:01) &lt;StephanR&gt;     intx StackYellowPages                          = 3                                   {pd product}  
(12:01) &lt;StephanR&gt;     intx ThreadStackSize                           = 0                                   {pd product}  
(12:01) &lt;StephanR&gt;     bool UseOnStackReplacement                     = true                                {pd product}  
(12:01) &lt;StephanR&gt;     intx VMThreadStackSize                         = 0                                   {pd product}  
(12:01) &lt;StephanR&gt;openjdk version "1.8.0_242"  
(12:01) &lt;StephanR&gt;OpenJDK Runtime Environment Corretto-8.242.08.1 (build 1.8.0_242-b08)  
(12:01) &lt;StephanR&gt;OpenJDK 64-Bit Server VM Corretto-8.242.08.1 (build 25.242-b08, mixed mode)  
(12:01) &lt;StephanR&gt;C:\Users\sr&gt;java -Xss2048k -XX:+PrintFlagsFinal -version | grep -i stack  
(12:01) &lt;StephanR&gt;     intx CompilerThreadStackSize                   = 0                                   {pd product}  
(12:01) &lt;StephanR&gt;    uintx GCDrainStackTargetSize                    = 64                                  {product}  
(12:01) &lt;StephanR&gt;     bool JavaMonitorsInStackTrace                  = true                                {product}  
(12:01) &lt;StephanR&gt;    uintx MarkStackSize                             = 4194304                             {product}  
(12:01) &lt;StephanR&gt;    uintx MarkStackSizeMax                          = 536870912                           {product}  
(12:01) &lt;StephanR&gt;     intx MaxJavaStackTraceDepth                    = 1024                                {product}  
(12:01) &lt;StephanR&gt;     bool OmitStackTraceInFastThrow                 = true                                {product}  
(12:01) &lt;StephanR&gt;     intx OnStackReplacePercentage                  = 140                                 {pd product}  
(12:01) &lt;StephanR&gt;     intx StackRedPages                             = 1                                   {pd product}  
(12:01) &lt;StephanR&gt;     intx StackShadowPages                          = 6                                   {pd product}  
(12:01) &lt;StephanR&gt;     bool StackTraceInThrowable                     = true                                {product}  
(12:01) &lt;StephanR&gt;     intx StackYellowPages                          = 3                                   {pd product}  
(12:01) &lt;StephanR&gt;     intx ThreadStackSize                          := 2048                                {pd product}  
(12:01) &lt;StephanR&gt;     bool UseOnStackReplacement                     = true                                {pd product}  
(12:01) &lt;StephanR&gt;     intx VMThreadStackSize                         = 0                                   {pd product}  
(12:01) &lt;StephanR&gt;openjdk version "1.8.0_242"  
(12:01) &lt;StephanR&gt;OpenJDK Runtime Environment Corretto-8.242.08.1 (build 1.8.0_242-b08)  
(12:01) &lt;StephanR&gt;OpenJDK 64-Bit Server VM Corretto-8.242.08.1 (build 25.242-b08, mixed mode)  
(12:02) &lt;tfr42&gt;It was "-Xmx1024m -Xss128m -XX:-UseGCOverheadLimit -Xincgc "  
(12:04) &lt;copierrj&gt;https://github.com/deegree/deegree3/blob/c86c9eb27efc775038c2d4be9f4c2adbbeae3ee0/deegree-tests/deegree-wms-similarity-tests/pom.xml#L76  
(12:06) &lt;StephanR&gt;https://docs.oracle.com/javase/8/docs/technotes/tools/unix/java.html  
(12:07) &lt;StephanR&gt;Defaults in JDK8: Linux/i386 (32-bit): 320 KB Linux/x64 (64-bit): 1024 KB  
(12:08) &lt;tfr42&gt;http://buildserver.deegree.org/view/Pull%20Requests/job/deegree%20PR/job/master/9/execution/node/3/ws/  
(12:08) &lt;tfr42&gt;http://buildserver.deegree.org/view/Pull%20Requests/job/deegree%20PR/job/master/9/execution/node/3/ws/deegree-tests/deegree-compliance-tests/target/surefire-reports/  
(12:09) &lt;StephanR&gt;http://buildserver.deegree.org/view/Pull%20Requests/job/deegree%20PR/job/master/9/execution/node/3/ws/deegree-tests/deegree-wms-similarity-tests/target/surefire-reports/  
(12:09) &lt;StephanR&gt;Here are some *.dumpstream  
(12:10) &lt;copierrj&gt;surefire2566309744372038471tmp surefire_101904520389843991012tmp  
(12:10) &lt;StephanR&gt;One of the *.dumpstream files contains the text:  
(12:10) &lt;StephanR&gt;Error: Could not find or load main class PR.branches.master.workspace.deegree-tests.deegree-wms-similarity-tests.src.test.requests.  
(12:16) &lt;stenger&gt;http://buildserver.deegree.org/view/Pull%20Requests/job/deegree%20PR/job/master/9/execution/node/3/ws/deegree-tests/deegree-wms-similarity-tests/target/surefire-reports/2020-02-24T14-02-03_396.dumpstream/*view*/  
(12:20) &lt;copierrj&gt;next meeting 20th?  
(12:20) &lt;copierrj&gt;+1  
(12:21) &lt;tfr42&gt;+1  
(12:21) &lt;stenger&gt;+1  
(12:22) &lt;StephanR&gt;+1 (only chat log)  
(12:23) &lt;copierrj&gt;bye  
(12:23) &lt;StephanR&gt;bye  
