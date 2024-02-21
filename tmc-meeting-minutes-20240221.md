# Meeting Minutes 2024-02-21

(16:54) - https://www.deegree.org (#deegree)  
(16:58) - tfr42 joined  
(17:00) - copierrj joined  
(17:00) &lt;copierrj&gt;hi  
(17:00) &lt;StephanR&gt;Hi  
(17:01) &lt;tfr42&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/vvj-pqrv-hpm  
(17:01) - stenger joined  
(17:01) &lt;stenger&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/vvj-pqrv-hpm  
(17:04) &lt;tfr42&gt;What is on our agenda?  
(17:06) &lt;tfr42&gt;Open tasks from last meeting?  
(17:06) &lt;StephanR&gt;Meeting minutes from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240207  
(17:07) &lt;StephanR&gt;Dependabot  
(17:08) &lt;stenger&gt;FOSS4G Europe update  
(17:09) &lt;stenger&gt;3.6 milestone release  
(17:10) &lt;tfr42&gt;Releasing Bugfix Version 3.5.6 and early access 3.6 milesone build  
(17:11) &lt;tfr42&gt;Open PR  
(17:13) &lt;tfr42&gt;Short discussion on https://github.com/deegree/deegree3/pull/1631  
(17:13) &lt;log-bot_&gt;deegree3#1631 Re-enable logging when running tests in maven build [enhancement,TMC discussion,CI and build]  
(17:13) &lt;log-bot_&gt;deegree3#1631  stephanr wants to merge 1 commits (1 files) from gritGmbH:enhancement/re-enable-logger-in-maven-build  
(17:13) &lt;log-bot_&gt;deegree3#1631  build success at 2024-02-07 17:56 see https://buildserver.deegree.org/job/pull-request/job/PR-1631/4/display/redirect  
(17:14) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1628  
(17:14) &lt;log-bot_&gt;deegree3#1628 Migration of JAI to Eclipse ImageN [TMC discussion,contributions welcome,dependencies,core]  
(17:14) &lt;log-bot_&gt;deegree3#1628  tfr42 opened this issue on 2024-01-11 09:28 * updated 2024-01-24 16:30 * 2 comments  
(17:18) &lt;tfr42&gt;That's it  
(17:20) &lt;tfr42&gt;Conclusion regarding the migration of JAI to Eclipse ImageN is preparing a PR with the new dependencies and the changed import packages. But this requires manual testing since the automated tests are not sufficient.  
(17:20) &lt;tfr42&gt;Volunteers are welcome  
(17:21) &lt;copierrj&gt;+1  
(17:21) &lt;stenger&gt;+1  
(17:21) &lt;tfr42&gt;+1  
(17:21) &lt;StephanR&gt;+1  
(17:25) &lt;tfr42&gt;This change shall be documented in https://github.com/deegree/deegree3/wiki/Upgrading-deegree-webservices#from-35x-to-360 that may be outdated image formats are not supported anymore  
(17:25) &lt;stenger&gt;+1  
(17:25) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1631  
(17:28) &lt;copierrj&gt;+1  
(17:39) &lt;stenger&gt;+1  
(17:41) &lt;tfr42&gt; +1 (and adding a hint in https://github.com/deegree/deegree3/wiki/Developer-guidelines#logging how to get log output when running unit tests inside an IDE)  
(17:41) &lt;StephanR&gt;+1 (and adding a hint to #1606)  
(17:43) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1631  
(17:43) &lt;tfr42&gt;merged  
(17:43) &lt;log-bot_&gt;deegree3#1631 CLOSED NOT-MERGEABLE Re-enable logging when running tests in maven build [enhancement,TMC discussion,CI and build]  
(17:43) &lt;log-bot_&gt;deegree3#1631  stephanr wants to merge 1 commits (1 files) from gritGmbH:enhancement/re-enable-logger-in-maven-build  
(17:43) &lt;log-bot_&gt;deegree3#1631  build success at 2024-02-07 17:56 see https://buildserver.deegree.org/job/pull-request/job/PR-1631/4/display/redirect  
(17:44) &lt;tfr42&gt;Next PR prepared by dependbot  
(17:44) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1636 is failing  
(17:44) &lt;log-bot_&gt;deegree3#1636 Bump com.jayway.jsonpath:json-path from 2.7.0 to 2.9.0 [dependencies]  
(17:44) &lt;log-bot_&gt;deegree3#1636  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/com.jayway.jsonpath-json-path-2.9.0  
(17:44) &lt;log-bot_&gt;deegree3#1636  build error at 2024-02-07 17:44 see https://buildserver.deegree.org/job/pull-request/job/PR-1636/3/display/redirect  
(17:45) &lt;tfr42&gt;skipped for today  
(17:45) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1647 is failing too  
(17:45) &lt;log-bot_&gt;deegree3#1647 Bump org.postgresql:postgresql from 42.5.4 to 42.7.2 [dependencies]  
(17:45) &lt;log-bot_&gt;deegree3#1647  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.postgresql-postgresql-42.7.2  
(17:45) &lt;log-bot_&gt;deegree3#1647  build error at 2024-02-21 01:21 see https://buildserver.deegree.org/job/pull-request/job/PR-1647/1/display/redirect  
(17:56) &lt;tfr42&gt;skipped for now  
(17:57) &lt;tfr42&gt;may require changing the version to 4.5.5 (https://search.maven.org/artifact/org.postgresql/postgresql/42.5.5/jar)  
(17:57) &lt;stenger&gt;+1  
(17:58) &lt;copierrj&gt;+1  
(17:59) &lt;tfr42&gt;+1  
(18:00) &lt;StephanR&gt;+1  
(18:00) &lt;tfr42&gt;Pull request will be prepared and merged next TMC meeting  
(18:00) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1648  
(18:00) &lt;log-bot_&gt;deegree3#1648 Upgrade PostgreSQL jdbc driver  
(18:00) &lt;log-bot_&gt;deegree3#1648  copierrj wants to merge 1 commits (1 files) from deegree:upgrade_postgresql_jdbc  
(18:00) &lt;tfr42&gt;The PR https://github.com/deegree/deegree3/pull/1641 is updating a dependency of an uncoupled module. I do propose to skip this as well  
(18:00) &lt;log-bot_&gt;deegree3#1641 NOT-MERGEABLE Bump org.springframework:spring-context from 3.2.18.RELEASE to 5.2.22.RELEASE in /uncoupled/deegree-spring [dependencies]  
(18:00) &lt;log-bot_&gt;deegree3#1641  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/uncoupled/deegree-spring/org.springframework-spring-context-5.2.22.RELEASE  
(18:00) &lt;log-bot_&gt;deegree3#1641  build success at 2024-02-07 17:43 see https://buildserver.deegree.org/job/pull-request/job/PR-1641/2/display/redirect  
(18:04) &lt;tfr42&gt;And we may remove the unused and uncoupled modules from main.  
(18:04) - copierrj quit (Quit: Client closed)  
(18:05) - copierrj joined  
(18:05) &lt;tfr42&gt;Let's open an issue for this topic  
(18:06) &lt;StephanR&gt;+1  
(18:07) &lt;copierrj&gt;+1  
(18:07) &lt;tfr42&gt;Finally a short discussion on PR https://github.com/deegree/deegree3/pull/1645  
(18:07) &lt;log-bot_&gt;deegree3#1645 DRAFT Fixed web.xml and faces-config.xml deployment descriptor [console,core]  
(18:07) &lt;log-bot_&gt;deegree3#1645  tfr42 wants to merge 1 commits (8 files) from lat-lon:fix/faces4Uris  
(18:07) &lt;log-bot_&gt;deegree3#1645  build success at 2024-02-16 19:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1645/1/display/redirect  
(18:07) &lt;stenger&gt;Issue was created to remove uncoupled modules: https://github.com/deegree/deegree3/issues/1649  
(18:08) &lt;log-bot_&gt;deegree3#1649 Remove uncoupled modules  
(18:08) &lt;log-bot_&gt;deegree3#1649  dstenger opened this issue on 2024-02-21 17:07 * updated 2024-02-21 17:07 * 0 comments  
(18:08) &lt;tfr42&gt;Build for PR-1645 completed successfully  
(18:08) &lt;tfr42&gt;https://buildserver.deegree.org/job/pull-request/view/change-requests/job/PR-1645/  
(18:11) &lt;stenger&gt;+1 (as shortcomings are documented)  
(18:11) &lt;copierrj&gt;+1  
(18:11) &lt;StephanR&gt;+1  
(18:11) &lt;tfr42&gt;+1 (comment about current issues in console added to PR)  
(18:11) &lt;StephanR&gt;merged  
(18:16) &lt;tfr42&gt;Link to https://tomcat.apache.org/tomcat-10.1-doc/cdi.html how to use CDI 2 in Tomcat 10.1 added to the PR.  
(18:17) &lt;copierrj&gt;vote on https://github.com/deegree/deegree3/pull/1648  
(18:17) &lt;log-bot_&gt;deegree3#1648 Upgrade PostgreSQL jdbc driver  
(18:17) &lt;log-bot_&gt;deegree3#1648  copierrj wants to merge 1 commits (1 files) from deegree:upgrade_postgresql_jdbc  
(18:17) &lt;log-bot_&gt;deegree3#1648  build pending at 2024-02-21 17:17 see https://buildserver.deegree.org/job/pull-request/job/PR-1648/display/redirect  
(18:17) &lt;tfr42&gt;+1  
(18:17) &lt;copierrj&gt;+1  
(18:17) &lt;StephanR&gt;+1  
(18:17) &lt;stenger&gt;+1  
(18:18) &lt;copierrj&gt;merged  
(18:18) &lt;stenger&gt;https://talks.osgeo.org/foss4g-europe-2024/p/voting/signup/  
(18:19) &lt;tfr42&gt;Next meeting  
(18:20) &lt;copierrj&gt;6th of March  
(18:20) &lt;stenger&gt;+1  
(18:20) &lt;copierrj&gt;17:00h  
(18:20) &lt;StephanR&gt;+1  
(18:20) &lt;copierrj&gt;+1  
(18:20) &lt;tfr42&gt;+1  
(18:20) &lt;tfr42&gt;Thanks and talk to you soon  
