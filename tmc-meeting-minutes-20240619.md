# Meeting Minutes 2024-06-19

(17:00) &lt;stenger&gt;Hi  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;tfr42&gt;Hi  
(17:02) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/zwc-bbgj-cbj  
(17:05) &lt;tfr42&gt;What is on our agenda for today?  
(17:05) &lt;tfr42&gt;Chat log from last meeting  
(17:06) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-202405  
(17:06) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240508  
(17:06) &lt;StephanR&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240522  
(17:07) &lt;stenger&gt;Recap of code sprint in Dortmund  
(17:08) &lt;tfr42&gt;Important PR for infrastructure (nexus)  
(17:09) &lt;tfr42&gt;PR for deegree webservices  
(17:10) &lt;tfr42&gt;Open issues to discuss  
(17:10) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1718  
(17:10) &lt;log-bot&gt;deegree3#1718 Clearify the use of Spring BOM in deegree root POM dependencyManagement section [TMC discussion]  
(17:10) &lt;log-bot&gt;deegree3#1718  tfr42 opened this issue on 2024-06-18 15:16 * updated 2024-06-18 15:19 * 0 comments  
(17:10) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/1698  
(17:10) &lt;log-bot&gt;deegree3#1698 Question: How to define outputFormat parameter for WFS at operation level? [question]  
(17:10) &lt;log-bot&gt;deegree3#1698  Kate-Lyndegaard opened this issue on 2024-06-06 10:20 * updated 2024-06-10 07:31 * 2 comments  
(17:10) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/1689  
(17:10) &lt;log-bot&gt;deegree3#1689 Unable to insert negative coordinate values in MS SQL Server [bug]  
(17:10) &lt;log-bot&gt;deegree3#1689  datsnew opened this issue on 2024-05-30 11:52 * updated 2024-06-19 09:25 * 2 comments  
(17:12) &lt;stenger&gt;FOSS4G Europe in Tartu  
(17:12) &lt;julianzz98&gt;FOSS4G Brazil in Belém  
(17:12) &lt;tfr42&gt;Anything else?  
(17:13) &lt;tfr42&gt;Ok, then let's start with the "recap of the code sprint".  
(17:13) &lt;tfr42&gt;The people from BaseStack are asking for feeback.  
(17:22) &lt;tfr42&gt;Wiki page https://github.com/deegree/deegree3/wiki/CodeSprint_20240606_BaseStack  
(17:23) &lt;tfr42&gt;I will add some highlights to the outcome sections  
(17:25) &lt;stenger&gt;Next topic "FOSS4G Europe in Tartu"  
(17:25) &lt;tfr42&gt;If you would like a PR or issue to be mentioned please post it here  
(17:26) &lt;tfr42&gt;Slides need to be updated for 3.6  
(17:26) &lt;tfr42&gt;Community events like code sprint should be mentioned  
(17:28) &lt;tfr42&gt;Anything else to mention?  
(17:29) &lt;stenger&gt;Link to talk: https://talks.osgeo.org/foss4g-europe-2024/talk/N9ZHES/  
(17:30) &lt;tfr42&gt;support of Java 17 and Tomcat 10 should be mentioned  
(17:31) &lt;stenger&gt;I will be at FOSS4G in Tartu and present the current developments of the deegree project.  
(17:31) &lt;tfr42&gt;That's great  
(17:32) &lt;tfr42&gt;FOSS4G Brazil in Belém  
(17:32) &lt;julianzz98&gt;Call for Papers https://2024.foss4g.org/en/call-for-papers/  
(17:32) &lt;julianzz98&gt;is open right now  
(17:33) &lt;julianzz98&gt;https://talks.osgeo.org/foss4g-2024/cfp  
(17:33) &lt;tfr42&gt; Open call for general talks: From May 8, 2024 to July 12, 2024.  
(17:34) &lt;julianzz98&gt;I am going to hand in a proposal for deegree  
(17:35) &lt;julianzz98&gt;For the "State of Software"  
(17:36) &lt;tfr42&gt;+1  
(17:36) &lt;StephanR&gt;+1  
(17:36) &lt;stenger&gt;+1  
(17:37) &lt;tfr42&gt;Ok, then next topic Pull request  
(17:37) &lt;tfr42&gt;Let's start with infrastructure changes  
(17:38) &lt;tfr42&gt;https://github.com/deegree/infrastructure/pull/97  
(17:38) &lt;tfr42&gt;+1  
(17:38) &lt;stenger&gt;+1  
(17:39) &lt;StephanR&gt;+1  
(17:39) &lt;julianzz98&gt;+1  
(17:39) &lt;StephanR&gt;merged  
(17:54) &lt;tfr42&gt;PR for deegree webservices - main branch (3.6)  
(17:55) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1716  
(17:55) &lt;log-bot&gt;deegree3#1716 Upgraded primefaces to version 13.0.10/11 [CVE,dependencies]  
(17:55) &lt;log-bot&gt;deegree3#1716  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/upgradePrimefacesCVE  
(17:55) &lt;log-bot&gt;deegree3#1716  build success at 2024-06-17 19:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1716/1/display/redirect  
(17:55) &lt;StephanR&gt;FYI The container for nexus had issues starting after system updates in the code-sprint. After switching from docker-compose (standalone) to docker compose (plugin) the container started without issue  
(17:56) &lt;tfr42&gt;+1  
(17:56) &lt;StephanR&gt;FYI tomorrow i will prepare a update for the infrasturcture documentation  
(17:56) &lt;stenger&gt;+1  
(17:56) &lt;StephanR&gt;+1 #1716  
(17:56) &lt;julianzz98&gt;+1  
(17:58) &lt;tfr42&gt;+1 #1716  
(17:58) &lt;julianzz98&gt;+1 #1716  
(17:58) &lt;stenger&gt;+1 #1716  
(17:58) &lt;StephanR&gt;merged  
(17:59) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1689  
(17:59) &lt;log-bot&gt;deegree3#1689 Unable to insert negative coordinate values in MS SQL Server [bug]  
(17:59) &lt;log-bot&gt;deegree3#1689  datsnew opened this issue on 2024-05-30 11:52 * updated 2024-06-19 09:25 * 2 comments  
(18:00) &lt;StephanR&gt;on this topic, after googling it again today new results came up which seems to be related to the used locale  
(18:00) &lt;StephanR&gt;https://github.com/adoptium/adoptium-support/issues/709  
(18:00) &lt;log-bot&gt;adoptium-support#709 Invalid minus sign in DecimalFormatSymbols for "hr" locale [bug,jbs:reported,keep]  
(18:00) &lt;log-bot&gt;adoptium-support#709  mnorsic opened this issue on 2023-02-14 15:51 * updated 2023-05-17 01:33 * 2 comments  
(18:01) &lt;StephanR&gt;https://bugs.openjdk.org/browse/JDK-8302552  
(18:01) &lt;StephanR&gt;the adoptium one also mentions: ...but some weird hex character 0x2212  
(18:02) &lt;StephanR&gt;Added a note to #1689 referencing the issues upstream and ask to test in english locale  
(18:03) &lt;StephanR&gt;Proposal for next meeting 2024-07-03 17:00 ?  
(18:03) &lt;stenger&gt;0  
(18:03) &lt;stenger&gt;(will be at FOSS4G in Tartu)  
(18:03) &lt;julianzz98&gt;0 (vacation)  
(18:03) &lt;StephanR&gt;+1  
(18:03) &lt;tfr42&gt;+1  
(18:05) &lt;tfr42&gt;Thank you  
(18:05) &lt;tfr42&gt;Talk to you in two weeks  