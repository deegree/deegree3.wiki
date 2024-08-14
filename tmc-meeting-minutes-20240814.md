# Meeting Minutes 2024-08-14

(17:02) &lt;tfr42&gt;Hi  
(17:02) &lt;StephanR&gt;Hi  
(17:06) - julianzz98 joined  
(17:06) &lt;julianzz98&gt;I got disconnected  
(17:06) &lt;julianzz98&gt;do you have a link?  
(17:06) &lt;StephanR&gt;https://meet.google.com/dtt-xdwj-qhm  
(17:06) &lt;julianzz98&gt;Thanks  
(17:07) &lt;StephanR&gt;Meeting Minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240717  
(17:08) &lt;tfr42&gt;Let's collect the tasks for today's meeting  
(17:08) &lt;stenger&gt;deegree ogcapi release  
(17:08) &lt;stenger&gt;deegree ogcapi release  
(17:08) &lt;stenger&gt;PRs for deegree3  
(17:09) - copierrj joined  
(17:09) &lt;copierrj&gt;hi  
(17:09) &lt;StephanR&gt;Hi  
(17:09) &lt;StephanR&gt;https://meet.google.com/dtt-xdwj-qhm  
(17:09) &lt;julianzz98&gt;Status update FOSS4G  
(17:11) &lt;julianzz98&gt;New INSPIRE workspace for deegree 3.5 (?)  
(17:13) &lt;stenger&gt;new deegree3 issues  
(17:13) &lt;tfr42&gt;Ok, then let's start  
(17:13) &lt;julianzz98&gt;https://talks.osgeo.org/foss4g-2024/p/voting/signup/  
(17:14) &lt;julianzz98&gt;Please vote, voting open until 16.08 :)  
(17:14) &lt;tfr42&gt;voting is open until August 16  
(17:16) &lt;tfr42&gt;Next topic  - New INSPIRE workspace for deegree 3.5/3.6  
(17:25) &lt;julianzz98&gt;https://www.deegree.org/demo/  
(17:26) &lt;julianzz98&gt;We could remove the content here and replace it with the documentation/workflow  
(17:28) &lt;tfr42&gt;And the deegree handbook needs to be updated. Removing the section aboutthe  INSPIRE workspace example. And instead linking to a running demo based.  
(17:28) &lt;julianzz98&gt;Working example that is referenced to  
(17:30) &lt;StephanR&gt;My proposal here would be to add this demo as an seperated repository including documentation that can be link in the documentation and replace the old inspire tutorial in the handbook  
(17:30) &lt;stenger&gt;+1  
(17:30) &lt;julianzz98&gt;+1  
(17:30) &lt;tfr42&gt;+1  
(17:30) &lt;copierrj&gt;+1  
(17:31) &lt;tfr42&gt;Ok, then next topic  
(17:31) &lt;tfr42&gt;deegree ogcapi release v1.3.0 is available  
(17:32) &lt;tfr42&gt;Download is available from Jenkins Ci  
(17:32) &lt;tfr42&gt;https://buildserver.deegree.org/view/deegree-ogcapi/job/deegree-ogcapi-release-pipeline/16/  
(17:32) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-1.3.0  
(17:32) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/issues/71  
(17:35) &lt;tfr42&gt;There are two open tasks:  
(17:35) &lt;tfr42&gt;publish schema files for OGC API - Schema files for deegree ogcapi are not published on server #19  
(17:35) &lt;tfr42&gt;publish documentation for OGC API - deegree ogcapi handbook is not published on website #20  
(17:35) &lt;StephanR&gt;https://github.com/deegree/infrastructure/blob/main/jenkins/deegree-3.5-publish/Jenkinsfile  
(17:36) &lt;tfr42&gt;I do propose to prepare a script/CI pipeline to publish both on our server. Any volunteers?  
(17:39) &lt;julianzz98&gt;I volunteer  
(17:39) &lt;tfr42&gt;+1  
(17:39) &lt;copierrj&gt;great!  
(17:40) &lt;julianzz98&gt;the goal is to get it done until the next TMC meeting  
(17:40) &lt;StephanR&gt;great  
(17:44) &lt;stenger&gt;great, thank you  
(17:50) &lt;julianzz98&gt;Next topic PRs for deegree3  
(17:52) &lt;stenger&gt;https://github.com/deegree/infrastructure/issues/76  
(17:59) &lt;tfr42&gt;I do propose to move the ssh keys to Jenkins credentials and continue to work on tasks https://github.com/deegree/infrastructure/issues/87  
(18:00) &lt;stenger&gt;+1  
(18:00) &lt;copierrj&gt;+1  
(18:00) &lt;StephanR&gt;+1  
(18:00) &lt;julianzz98&gt;+1  
(18:02) &lt;StephanR&gt;I will add an comment regarding naming of keys to the issue  
(18:04) &lt;tfr42&gt;Ok, let's continue for 5 min to merge some PR  
(18:05) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1724  
(18:05) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1724  
(18:08) &lt;stenger&gt;+1  
(18:08) &lt;copierrj&gt;+1  
(18:09) &lt;julianzz98&gt;+0  
(18:09) &lt;StephanR&gt;+1 on the PR (but i am unsure if the issue should be closed as well)  
(18:10) &lt;tfr42&gt;+1  
(18:11) &lt;StephanR&gt;merged  
(18:12) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1729  
(18:24) &lt;tfr42&gt;this PR requires more discussion  
(18:24) &lt;tfr42&gt;I've added a comment which needs to be done.   
(18:24) &lt;julianzz98&gt;I can do more testing in regards of the PR  
(18:25) &lt;tfr42&gt;Ok, great!  
(18:25) &lt;StephanR&gt;As were are currently do not test any SQL code against a live database it would be nice to get feedback of any of the not implemeted databases (MSSQL/Oracle) still work as before.  
(18:25) &lt;tfr42&gt;Next TMC meeting 28th of Aug, same time  
(18:25) &lt;stenger&gt;+1  
(18:25) &lt;tfr42&gt;1700-1800 CEST  
(18:25) &lt;copierrj&gt;+1  
(18:25) &lt;tfr42&gt;+1  
(18:25) &lt;StephanR&gt;+1  
(18:26) &lt;julianzz98&gt;+1  
(18:26) &lt;julianzz98&gt;ok, see you soon!  
(18:26) &lt;copierrj&gt;+1  
(18:27) &lt;tfr42&gt;Ok, thank you. Talk to you soon.  
(18:27) &lt;copierrj&gt;bye  
(18:27) &lt;tfr42&gt;bye  
(18:27) &lt;stenger&gt;Bye  
