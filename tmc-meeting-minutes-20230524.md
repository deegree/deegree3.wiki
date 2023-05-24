# Meeting Minutes 2023-05-24

(17:03) &lt;copierrj&gt;hi  
(17:03) &lt;StephanR&gt;Hi  
(17:03) &lt;StephanR&gt;https://meet.google.com/bae-rwzg-xtf  
(17:03) &lt;tfr&gt;hi  
(17:05) &lt;tfr&gt;Welcome to our TMC meeting  
(17:06) &lt;tfr&gt;What is on our agenda for today?  
(17:06) &lt;tfr&gt;Any open tasks from last meeting?  
(17:06) - log-bot joined  
(17:07) &lt;StephanR&gt;Meeting minutes from last week https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230517  
(17:08) &lt;StephanR&gt;- Start release job for 3.5-RC1  
(17:09) &lt;tfr&gt;- Status of testing 3.4.33  
(17:09) &lt;tfr&gt;- Slides for AGM 2023 (FOSS4G)  
(17:10) &lt;tfr&gt;- PR for release 3.5  
(17:11) &lt;tfr&gt;- Question from user about geometries (https://github.com/deegree/deegree3/issues/1521)  
(17:11) &lt;log-bot&gt;deegree3#1521 deduplication of repeated points  
(17:11) &lt;log-bot&gt;deegree3#1521  jeroenk1 opened this issue on 2023-05-23 11:18 * updated 2023-05-23 15:08 * 0 comments  
(17:12) &lt;tfr&gt;Anything else for today?  
(17:13) &lt;dstenger[m]&gt;PRs of deegree-ogcapi  
(17:13) &lt;tfr&gt;Ok, then shall we start with the questions raised on GitHub?  
(17:14) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1521  
(17:21) &lt;tfr&gt;Here is my draft answer:Thank you for your feedback and the effort you put in the investigation. Can you describe in more detail what is the expected behaviour? Is there visible (wrong) output of the current implementation?  
(17:22) &lt;StephanR&gt;fine for me  
(17:22) &lt;copierrj&gt;+1  
(17:22) &lt;dstenger[m]&gt;+1  
(17:23) &lt;tfr&gt;https://github.com/deegree/deegree3/issues/1518  
(17:23) &lt;log-bot&gt;deegree3#1518 Reprojection from EPSG:3857 to EPSG:31468 [crs]  
(17:23) &lt;log-bot&gt;deegree3#1518  Kate-Lyndegaard opened this issue on 2023-05-17 10:03 * updated 2023-05-22 16:15 * 0 comments  
(17:26) &lt;tfr&gt;Here is my proposal for the answer: Thank you for your feedback and the effort you put in the investigation. Can you tell us, if this behaviour is still present in the latest versions of deegree webservices 3.4/3.5?  
(17:26) &lt;dstenger[m]&gt;+1  
(17:27) &lt;StephanR&gt;+1  
(17:28) &lt;copierrj&gt;https://github.com/deegree/deegree3/commit/e5c09b41e258a96aa23f3cddea3b83406cbb7e6b  
(17:33) &lt;tfr&gt;Then short info about the slides for AGM 2023 (FOSS4G): https://docs.google.com/presentation/d/1Ev7RrX_L4fmsRPcu36Z1aMgvoRyLdOpY8dH6Pf4FTxE (slide 85)   
(17:35) &lt;copierrj&gt;+1  
(17:35) &lt;dstenger[m]&gt;+1  
(17:35) &lt;StephanR&gt;+1  
(17:36) &lt;tfr&gt;Status of testing 3.4.33: so far no bug was reported. We are waiting for more feedback  
(17:37) &lt;tfr&gt;Now let's move on with   
(17:37) &lt;tfr&gt;PR for release 3.5  
(17:38) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1520  
(17:38) &lt;log-bot&gt;deegree3#1520 Enable release perform for 3.5 line with maven 3.9 [CI and build]  
(17:38) &lt;log-bot&gt;deegree3#1520  tfr42 wants to merge 1 commits (1 files) from deegree:enableRelease  
(17:38) &lt;log-bot&gt;deegree3#1520  build success at 2023-05-22 16:57 see https://buildserver.deegree.org/job/pull-request/job/enableRelease/1/display/redirect  
(17:38) &lt;log-bot&gt;deegree3#1520  build success at 2023-05-22 18:57 see https://buildserver.deegree.org/job/pull-request/job/PR-1520/1/display/redirect  
(17:38) &lt;copierrj&gt;+1  
(17:39) &lt;tfr&gt;+1  
(17:39) &lt;dstenger[m]&gt;+1  
(17:39) &lt;StephanR&gt;+1  
(17:39) &lt;StephanR&gt;merged  
(17:40) &lt;tfr&gt;Build job started with 3.5-RC1 target version and next version 3.5.0-SNAPSHOT  
(17:41) &lt;tfr&gt;https://buildserver.deegree.org/job/deegree-3.5-release-pipeline/5/ is running  
(17:41) &lt;tfr&gt;keep fingers crossed!!!!  
(17:41) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1522  
(17:41) &lt;log-bot&gt;deegree3#1522 Fix links for build status badges for 3.4 and 3.5  [CI and build]  
(17:41) &lt;log-bot&gt;deegree3#1522  tfr42 wants to merge 2 commits (2 files) from lat-lon:fixBuildstatus  
(17:43) &lt;copierrj&gt;+1  
(17:43) &lt;StephanR&gt;+1  
(17:43) &lt;StephanR&gt;Preview with this: https://github.com/deegree/deegree3/blob/c50318ca6d55754bba94a86fa10b1f25fd9e8ebe/README.md  
(17:44) &lt;dstenger[m]&gt;+1  
(17:44) &lt;tfr&gt;+1  
(17:44) &lt;StephanR&gt;merged  
(17:45) &lt;tfr&gt;https://buildserver.deegree.org/job/deegree-3.5-release-pipeline/  
(17:54) &lt;dstenger[m]&gt;https://github.com/deegree/deegree-ogcapi/pull/99  
(17:54) &lt;log-bot&gt;deegree-ogcapi#99 Switched to official deegree repository [build,inProgress]  
(17:54) &lt;log-bot&gt;deegree-ogcapi#99  lgoltz wants to merge 1 commits (1 files) from lat-lon:useOfficialDeegreeVersion-61-71  
(17:54) &lt;log-bot&gt;deegree-ogcapi#99  build success at 2023-05-17 14:26 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-99/1/display/redirect  
(17:57) &lt;tfr&gt;The current pom references &lt;deegree-version&gt;3.5.0-SNAPSHOT&lt;/deegree-version&gt;  
(17:59) &lt;copierrj&gt;+1  
(17:59) &lt;tfr&gt;+1  
(17:59) &lt;dstenger[m]&gt;+1  
(17:59) &lt;StephanR&gt;+1  
(17:59) &lt;StephanR&gt;And i suggest to also close https://github.com/deegree/deegree-ogcapi/issues/61 as well  
(17:59) &lt;log-bot&gt;deegree-ogcapi#61 deegree ogcapi requires unmerged PR for deegree 3.5 [enhancement]  
(17:59) &lt;log-bot&gt;deegree-ogcapi#61  tfr42 opened this issue on 2022-11-21 09:46 * updated 2023-05-24 15:57 * 2 comments  
(18:00) &lt;StephanR&gt;merged #99  
(18:02) &lt;copierrj&gt;next meeting: 7th of june  
(18:02) &lt;copierrj&gt;17:00h-18:00h CET  
(18:02) &lt;tfr&gt;+1  
(18:03) &lt;StephanR&gt;+1  
(18:03) &lt;tfr&gt;Thank you and talk to you soon  
(18:03) &lt;copierrj&gt;bye  
(18:03) &lt;StephanR&gt;bye  
(18:03) - copierrj quit (Quit: Client closed)  
(18:03) &lt;dstenger[m]&gt;Bye  
(18:03) &lt;tfr&gt;bye  
