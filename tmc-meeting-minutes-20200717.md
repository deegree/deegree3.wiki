torfri42  
11:11:58  
Hi, sorry for being late.  
copierrj  
11:12:03  
hi  
never mind  
torfri42  
11:12:19  
Only the two of us?  
copierrj  
11:12:23  
looks like it  
torfri42  
11:12:37  
Ok, shall we start anyhow?  
copierrj  
11:12:48  
let's do that  
hangout?  
torfri42  
11:14:54  
https://hangouts.google.com/call/q36Z-ovrV3y7bF45Gzb1ACEI  
torfri42  
11:19:10  
What is on our agenda for today?  
Failed release build http://buildserver.deegree.org/job/deegree-3.4-master/222/  
torfri42  
11:20:56  
Questions on the mailing lists:  
https://sourceforge.net/p/deegree/mailman/message/37050703/  
and  
torfri42  
11:23:16  
https://github.com/deegree/deegree3-docker/issues/2  
from last TMC meeting https://github.com/deegree/deegree3/issues/1062  
torfri42  
11:35:34  
https://github.com/deegree/deegree3/issues/1072  
torfri42  
11:38:35  
Then let's start with the failed release build #222  
torfri42  
11:39:39  
http://buildserver.deegree.org/job/deegree-3.4-master/org.deegree$deegree-core-rendering-2d/222/test...  
→ StephanR has joined  
StephanR  
11:45:53  
Hi  
StephanR  
11:47:45  
Is the TMC meeting still going on?  
torfri42  
11:49:44  
Jep+  
copierrj  
11:50:32  
https://hangouts.google.com/call/q36Z-ovrV3y7bF45Gzb1ACEI  
http://buildserver.deegree.org/job/deegree-3.4-master/org.deegree$deegree-core-rendering-2d/222/cons...  
StephanR  
11:53:06  
base64 -d image.b64 > image.zip  
torfri42  
11:54:16  
on the server the directory /usr/local/tomcat/hudson/temp is empty. this may be since the build is 14 days old  
[12:11:07] ERROR: [AbstractSimilarityTest] Trying to store rendering_textstyling2_expected/rendering_textstyling2_actual in java.io.tmpdirResult returned for textstyling2 (base64 -d encoded.dat > failed-test.zip)  
torfri42  
12:04:20  
Oracle JDK 8u221 is used on Jenkins  
torfri42  
12:05:55  
Apdoptopenjdk jdk8u242-b08  
Corretto 8.242.08.1-linux-x64  
torfri42  
12:09:06  
And for your information there is a new view on Jenkins with all build which are failing http://buildserver.deegree.org/view/Failing%20Jobs/  
Build restarted http://buildserver.deegree.org/job/deegree-3.4-master/223/  
let's see if the issue remains  
Next meeting  
copierrj  
12:11:22  
31th of July?  
torfri42  
12:11:25  
+1  
copierrj  
12:11:30  
11:00h CES  
+1  
StephanR  
12:11:34  
+1  
torfri42  
12:11:36  
+1  
