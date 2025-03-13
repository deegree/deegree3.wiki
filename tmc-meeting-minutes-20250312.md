# Meeting Minutes 2025-03-12

(17:00) &lt;julianzz98&gt;hi  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;tfr42&gt;Hi  
(17:04) - dstenger joined  
(17:04) &lt;dstenger&gt;Hi  
(17:07) - copierrj joined  
(17:07) &lt;copierrj&gt;hi  
(17:07) &lt;StephanR&gt;Hi  
(17:07) &lt;dstenger&gt;Hi  
(17:07) &lt;StephanR&gt;https://meet.google.com/daq-htpp-tef  
(17:07) &lt;dstenger&gt;https://meet.google.com/daq-htpp-tef  
(17:07) &lt;tfr42&gt;Welcome to our TMC meeting.  
(17:08) &lt;tfr42&gt;What is on our agend for today?  
(17:09) &lt;copierrj&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250219  
(17:09) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1732  
(17:09) &lt;StephanR&gt;PR to Logback https://github.com/deegree/deegree3/pull/1783  
(17:10) &lt;dstenger&gt;Reference implementation renewal  
(17:12) &lt;tfr42&gt;User meeting and community code sprint at FOSSGIS 2025 conference  
(17:13) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1788  
(17:13) &lt;julianzz98&gt;PR documentation setup tables  
(17:13) &lt;dstenger&gt;Potential PRs for 3.6  
(17:14) &lt;tfr42&gt;Publish bugfix release of deegree ogcapi 1.3.4   
(17:14) &lt;tfr42&gt;Anything else?  
(17:14) &lt;StephanR&gt;Not from me  
(17:14) &lt;tfr42&gt;Well, then let's start with the user meeting and community sprint at FOSSGIS 2025  
(17:15) &lt;StephanR&gt;deegree User-Meeting on 2025-03-28 9:00 - 10:00 (Friday)  
(17:16) &lt;tfr42&gt;I will be present during the conference and also at the community code sprint on Saturday.  
(17:17) &lt;StephanR&gt;I will also be present for the conference and will probably also join on saturday for the community sprint.  
(17:18) &lt;tfr42&gt;There is a hackathon on Monday and Tuesday. But we have to decided not to post a challenge for deegree.  
(17:20) &lt;tfr42&gt;That's it about the FOSSGIS 2025 conference  
(17:23) &lt;tfr42&gt;The OSGeo board informed the community that less money is available for founding code sprints and travel grants.  
(17:24) &lt;tfr42&gt;So, we may ask for founding at FOSSGIS only  
(17:24) &lt;tfr42&gt;I can prepare a founding request  
(17:24) &lt;tfr42&gt;Next topic  
(17:24) &lt;tfr42&gt;Reference implementation renewal  
(17:25) &lt;dstenger&gt;Reference implementation renewal will be done in May.  
(17:26) &lt;tfr42&gt;I do propose to use the 3.6 release for the compliance renewal  
(17:26) &lt;StephanR&gt;+1  
(17:26) &lt;julianzz98&gt;+1  
(17:26) &lt;dstenger&gt;+1  
(17:26) &lt;tfr42&gt;+1  
(17:26) &lt;copierrj&gt;+1  
(17:29) &lt;dstenger&gt;I propose to use a URL without deegree version number for the RI. Instead, we should use a generic URL which does not change after one year. Do you agree to that?  
(17:29) &lt;tfr42&gt;+1  
(17:29) &lt;julianzz98&gt;+1  
(17:29) &lt;dstenger&gt;+1  
(17:29) &lt;StephanR&gt;+1  
(17:29) &lt;copierrj&gt;+1  
(17:31) &lt;julianzz98&gt;I propose to replace all demo instances with the deegree RI demo instances, see also changes made in https://github.com/deegree/deegree.github.io/pull/6  
(17:34) &lt;StephanR&gt;-1 to simply use the reference instance as the demo as well as we are creating a new dependency  
(17:34) &lt;julianzz98&gt;agree -1  
(17:35) &lt;StephanR&gt;As an alternative i would propose to reuse the ogcri container/setup to be also deployed on the demo endpoint/url  
(17:36) &lt;tfr42&gt;The demo is running currently on  deegree 3.4.32  
(17:37) &lt;dstenger&gt;+1  
(17:37) &lt;julianzz98&gt;+1  
(17:39) &lt;copierrj&gt;+1  
(17:39) &lt;tfr42&gt;+1  
(17:39) &lt;dstenger&gt;Another idea is to always deploy the latest release of deegree on the demo endpoint. Also, we might provide two demo endpoints: a stable one and a second with the latest developments  
(17:41) &lt;StephanR&gt;+1 (use demo.deegree.org/deegree-webserivce/ as for PR https://github.com/deegree/deegree.github.io/pull/6)  
(17:41) &lt;tfr42&gt;+1  
(17:42) &lt;julianzz98&gt;+1  
(17:43) &lt;copierrj&gt;+1  
(17:45) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/1790  
(17:45) &lt;tfr42&gt;+1  
(17:45) &lt;StephanR&gt;+1  
(17:45) &lt;copierrj&gt;+1  
(17:46) &lt;dstenger&gt;+1  
(17:46) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/1791  
(17:46) &lt;dstenger&gt;+1  
(17:46) &lt;julianzz98&gt;+1  
(17:46) &lt;tfr42&gt;+0  
(17:46) &lt;StephanR&gt;+1  
(17:46) - log-bot joined  
(17:47) - log-bot quit (Remote host closed the connection)  
(17:47) &lt;copierrj&gt;+1 (when fully automated)  
(17:47) &lt;tfr42&gt;Ok, then let's continue with deegree ogcapi v1.3.4  
(17:47) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/releases/tag/deegree-ogcapi-1.3.4  
(17:47) - log-bot joined  
(17:49) &lt;tfr42&gt;I do propose to apply the same split of the the release prepare and perform step to the deegree3 repo, branch main and 3.5-main  
(17:49) &lt;tfr42&gt;as in PR https://github.com/deegree/deegree-ogcapi/pull/143  
(17:49) &lt;log-bot&gt;deegree-ogcapi#143 CLOSED NOT-MERGEABLE Split pipeline step for release prepare and release perform [build]  
(17:49) &lt;log-bot&gt;deegree-ogcapi#143  tfr42 wants to merge 1 commits (1 files) from deegree:fix/improveReleasePipeline-71  
(17:49) &lt;log-bot&gt;deegree-ogcapi#143  build success at 2025-02-05 14:49 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-143/1/display/redirect  
(17:50) &lt;dstenger&gt;+1  
(17:50) &lt;StephanR&gt;+1  
(17:50) &lt;copierrj&gt;+1  
(17:50) &lt;tfr42&gt;+1  
(17:50) &lt;julianzz98&gt;+1  
(17:50) &lt;tfr42&gt;I will provide PRs for next meeting.  
(17:51) &lt;tfr42&gt;Ok, then next topic  
(17:52) &lt;tfr42&gt;Any objections regarding issue https://github.com/deegree/deegree3/issues/1785  
(17:52) &lt;log-bot&gt;deegree3#1785 Upgrade/release for commons-dbcp dependency [dependencies]  
(17:52) &lt;log-bot&gt;deegree3#1785  mantuspglobal opened this issue on 2025-02-20 07:57 * updated 2025-02-20 09:55 * 1 comments  
(17:53) &lt;tfr42&gt;I am fine the proposed upgrade. I can provide the PR  
(17:53) &lt;dstenger&gt;+1  
(17:53) &lt;tfr42&gt;+1  
(17:53) &lt;copierrj&gt;+1  
(17:53) &lt;StephanR&gt;+1  
(17:54) &lt;tfr42&gt;Let's continue with PR   
(17:56) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1788  
(17:56) &lt;log-bot&gt;deegree3#1788 Add documentation for "setup tables" console functionality (3.6) [documentation,console]  
(17:56) &lt;log-bot&gt;deegree3#1788  julianzz98 wants to merge 3 commits (6 files) from lat-lon:updateDeegreeDocu-1764  
(17:56) &lt;log-bot&gt;deegree3#1788  build success at 2025-03-07 13:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1788/1/display/redirect  
(17:56) &lt;copierrj&gt;+1  
(17:56) &lt;dstenger&gt;+1  
(17:56) &lt;StephanR&gt;+1  
(17:56) &lt;tfr42&gt;+1  
(17:56) &lt;julianzz98&gt;+1  
(17:56) &lt;copierrj&gt;merged  
(17:57) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1786  
(17:57) &lt;log-bot&gt;deegree3#1786 Upgraded dependencies to latest bugfix versions  [dependencies]  
(17:57) &lt;log-bot&gt;deegree3#1786  lgoltz wants to merge 2 commits (3 files) from lat-lon:feature/upgradePluginsAndDependencies-XPLANBOX-3564  
(17:57) &lt;log-bot&gt;deegree3#1786  build success at 2025-03-10 09:08 see https://buildserver.deegree.org/job/pull-request/job/PR-1786/2/display/redirect  
(17:57) &lt;julianzz98&gt;+1  
(17:57) &lt;copierrj&gt;+1  
(17:57) &lt;dstenger&gt;+1  
(17:58) &lt;StephanR&gt;+1  
(17:58) &lt;copierrj&gt;merged  
(18:02) &lt;julianzz98&gt;root@97b33f684748:/usr/local/tomcat/webapps/deegree-webservices/WEB-INF/classes# ls  
(18:02) &lt;julianzz98&gt;log4j2.properties  
(18:05) &lt;julianzz98&gt;Regarding https://github.com/deegree/deegree3/pull/1783, I propose we postpone the merge since small changes are still to be made in order to clean up log4j2 references  
(18:05) &lt;log-bot&gt;deegree3#1783 Change logging framework to Logback and provide autoconfiguration [enhancement,TMC discussion,dependencies,breaking,core]  
(18:05) &lt;log-bot&gt;deegree3#1783  stephanr wants to merge 7 commits (20 files) from gritGmbH:enhancement/logback-with-autoconfiguration  
(18:05) &lt;log-bot&gt;deegree3#1783  build success at 2025-03-10 23:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1783/4/display/redirect  
(18:05) &lt;StephanR&gt;ok, lets postpone to next meeting  
(18:05) &lt;dstenger&gt;+1  
(18:06) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1732  
(18:06) &lt;log-bot&gt;deegree3#1732 Enhance bbox requests without geometry property to consider all geometry properties (3.6) [enhancement,needs discussion]  
(18:06) &lt;log-bot&gt;deegree3#1732  lgoltz wants to merge 1 commits (13 files) from lat-lon:feature/multipleGeomProperties-9885-32-3.6  
(18:06) &lt;log-bot&gt;deegree3#1732  build success at 2025-02-19 20:31 see https://buildserver.deegree.org/job/pull-request/job/PR-1732/14/display/redirect  
(18:16) &lt;tfr42&gt;Let's postpone the decision to the next meeting  
(18:16) &lt;tfr42&gt;And let's check when to meet next  
(18:16) &lt;julianzz98&gt;Next meeting on the 26.03.25?  
(18:16) &lt;tfr42&gt;+1  
(18:16) &lt;StephanR&gt;i will add an comment regarding the possible change in behaivior with indexing  
(18:17) &lt;julianzz98&gt;+1  
(18:17) &lt;tfr42&gt;+1  
(18:18) &lt;dstenger&gt;+1  
(18:18) &lt;copierrj&gt;+1  
(18:19) &lt;tfr42&gt;26 of March I won't be available. It is the first day of the FOSSGIS 2025 conference  
(18:19) &lt;tfr42&gt;Either one week later or one day earlier  
(18:19) &lt;julianzz98&gt;I would be fine with a meeting in a week  
(18:20) &lt;julianzz98&gt;since we postponed some PRs  
(18:20) &lt;tfr42&gt;2nd of April at 17:00 CET  
(18:20) &lt;dstenger&gt;+1  
(18:20) &lt;copierrj&gt;+1  
(18:20) &lt;julianzz98&gt;+1  
(18:20) &lt;StephanR&gt;+1  
(18:21) &lt;julianzz98&gt;byeee  
(18:21) &lt;tfr42&gt;Ok, then we are back into the regular schedule  
(18:21) &lt;copierrj&gt;bye  
(18:21) &lt;tfr42&gt;Talk to you in 3 weeks  
(18:21) &lt;tfr42&gt;beye  
(18:21) &lt;StephanR&gt;bye  
