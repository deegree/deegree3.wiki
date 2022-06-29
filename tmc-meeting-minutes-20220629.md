# TMC Meeting Minutes 2022-06-29

(17:01) &lt;stenger&gt;Hi  
(17:01) - tfr4248 joined  
(17:01) &lt;tfr4248&gt;hi  
(17:01) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/mfc-voji-tbf  
(17:03) - julianzz98 joined  
(17:04) - julianzz[m] joined  
(17:04) - julianzz98 quit (Client Quit)  
(17:04) &lt;StephanR&gt;https://meet.google.com/mfc-voji-tbf  
(17:07) &lt;StephanR&gt;Topics for today:  
(17:07) &lt;StephanR&gt;Meeting minutes from last meeting: https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220615  
(17:07) &lt;StephanR&gt;- Infrastructure  
(17:10) &lt;tfr4248&gt;PR for changing pipeline for deegree OGC API https://github.com/deegree/deegree-ogcapi/pull/45  
(17:12) &lt;StephanR&gt;Dependabot Alerts  
(17:16) &lt;tfr4248&gt;And open PR for deegree webservices and OGCAPI it time remains  
(17:17) &lt;tfr4248&gt;Ok, let's start with changing pipeline for deegree OGC API https://github.com/deegree/deegree-ogcapi/pull/45  
(17:19) &lt;StephanR&gt;+1  
(17:19) &lt;stenger&gt;+1  
(17:19) &lt;tfr4248&gt;+1  
(17:19) &lt;julianzz[m]&gt;+1  
(17:19) &lt;StephanR&gt;merged  
(17:21) &lt;tfr4248&gt;Let's continue with the upgrade of Nexus and Jenkins  
(17:21) &lt;tfr4248&gt;https://github.com/deegree/infrastructure/pull/39  
(17:22) &lt;tfr4248&gt;is upgrading Nexus to 3.34.1  
(17:23) &lt;stenger&gt;+1  
(17:23) &lt;StephanR&gt;+1  
(17:23) &lt;julianzz[m]&gt;+1  
(17:24) &lt;tfr4248&gt;+1  
(17:24) &lt;StephanR&gt;merged  
(17:24) &lt;tfr4248&gt;https://github.com/deegree/infrastructure/pull/40  
(17:24) &lt;tfr4248&gt;upgrading Jenkins to v2.346.1  
(17:26) &lt;stenger&gt;+1  
(17:26) &lt;julianzz[m]&gt;+1  
(17:26) &lt;tfr4248&gt;+1  
(17:26) &lt;StephanR&gt;+1  
(17:26) &lt;StephanR&gt;merged  
(17:26) &lt;StephanR&gt;now initating update on central  
(17:27) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/41  
(17:28) &lt;StephanR&gt;FYI docker recreated the nexus and jenkins container  
(17:30) &lt;StephanR&gt;This Jenkinsfile already ran (with a temporary direcotry) in this job http://buildserver.deegree.org/job/deegree-3.5-publish/7/  
(17:33) &lt;tfr4248&gt;+1  
(17:33) &lt;stenger&gt;+1  
(17:33) &lt;StephanR&gt;+1  
(17:33) &lt;julianzz[m]&gt;+1  
(17:34) &lt;tfr4248&gt;merged  
(17:34) - copierrj joined  
(17:35) &lt;copierrj&gt;hi  
(17:35) &lt;tfr4248&gt;hi  
(17:35) &lt;stenger&gt;Hi  
(17:35) &lt;StephanR&gt;Hi  
(17:35) &lt;stenger&gt;https://meet.google.com/mfc-voji-tbf  
(17:35) &lt;StephanR&gt;https://meet.google.com/mfc-voji-tbf  
(17:42) &lt;StephanR&gt;The jenkins container stopped (and did not restart) after updating the plugin, exited with code 5  
(17:42) &lt;StephanR&gt;there is a branch without pr https://github.com/deegree/infrastructure/compare/main...add_automatic_restart  
(17:43) &lt;StephanR&gt;I issued a docker-compose up -d, so the container is now starting  
(17:44) &lt;tfr4248&gt;https://docs.docker.com/config/containers/start-containers-automatically/  
(17:51) &lt;StephanR&gt;FYI i manually restarted jenkins  
(17:52) - copierrj quit (Quit: Client closed)  
(17:52) &lt;julianzz[m]&gt;https://github.com/deegree/deegree3/issues/1105  
(17:52) - copierrj joined  
(17:54) &lt;tfr4248&gt;Issue https://github.com/deegree/deegree3/issues/1105  
(17:54) &lt;julianzz[m]&gt;the corresponding PR for this issue  
(17:54) &lt;julianzz[m]&gt;https://github.com/deegree/deegree3/pull/1349  
(17:54) &lt;tfr4248&gt;for 3.4  
(17:54) &lt;julianzz[m]&gt;for deegree 3.4  
(17:54) &lt;tfr4248&gt;and https://github.com/deegree/deegree3/pull/1350 for 3.5  
(17:56) &lt;tfr4248&gt;build by https://buildserver.deegree.org/view/misc/job/internal/job/upload-ogc-schema/5/  
(17:57) &lt;copierrj&gt;https://github.com/deegree/ogc-schemas/pull/1  
(17:58) &lt;copierrj&gt;+1  
(17:58) &lt;StephanR&gt;+1  
(17:58) &lt;stenger&gt;+1  
(17:58) &lt;tfr4248&gt;+1  
(17:58) &lt;julianzz[m]&gt;+1  
(17:58) &lt;StephanR&gt;merged  
(17:59) &lt;tfr4248&gt;And now the votes for PR #deegree and #1349  
(18:00) &lt;stenger&gt;+1  
(18:00) &lt;StephanR&gt;+1  
(18:00) &lt;copierrj&gt;+1  
(18:00) &lt;tfr4248&gt;+1  
(18:00) &lt;julianzz[m]&gt;+1  
(18:00) &lt;StephanR&gt;merged  
(18:01) &lt;StephanR&gt;So please vote for https://github.com/deegree/deegree3/pull/1350 for 3.5  
(18:01) &lt;copierrj&gt;+1  
(18:01) &lt;tfr4248&gt;+1  
(18:01) &lt;StephanR&gt;+1  
(18:01) &lt;stenger&gt;+1  
(18:01) &lt;StephanR&gt;merged  
(18:02) &lt;StephanR&gt;Infrastructure https://github.com/deegree/infrastructure/pull/42  
(18:02) &lt;StephanR&gt;Includes updated passwordfile and typo fix in pipeline  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;tfr4248&gt;+1  
(18:02) &lt;julianzz[m]&gt;+1  
(18:03) &lt;stenger&gt;+1  
(18:04) &lt;StephanR&gt;Pipeline finisehd succesfully http://buildserver.deegree.org/job/deegree-3.5-publish/9  
(18:04) &lt;StephanR&gt;Schemas for 3.5 are available on https://schemas.deegree.org/3.5.0-SNAPSHOT/ and https://schemas.deegree.org/3.5/  
(18:05) &lt;julianzz[m]&gt;In order to release OSGeoLive 15.0 with the current deegree version, a new deegree-workspace-utah-light was created: https://github.com/deegree/deegree-workspaces/pull/13  
(18:06) &lt;copierrj&gt;+1  
(18:07) &lt;tfr4248&gt;+1  
(18:07) &lt;julianzz[m]&gt;+1  
(18:07) &lt;stenger&gt;+1  
(18:07) &lt;StephanR&gt;+1  
(18:08) &lt;StephanR&gt;merged  
(18:10) &lt;tfr4248&gt;I propose to zip and upload the workspaces into Nexus  
(18:10) &lt;copierrj&gt;+1  
(18:10) &lt;tfr4248&gt;and I can create a build job on Jenkins  
(18:10) &lt;stenger&gt;+1  
(18:10) &lt;StephanR&gt;+1  
(18:12) &lt;StephanR&gt;Proposal: That the workspaces do not need a sematic version number, the use of the date (yyyymmdd) should be sufficient  
(18:12) &lt;stenger&gt;+1  
(18:12) &lt;StephanR&gt;+1  
(18:13) &lt;tfr4248&gt;I do propose to build deegree webservices v3.4.32 with the reduced ogcschemas file  
(18:14) &lt;stenger&gt;+1  
(18:14) &lt;julianzz[m]&gt;+1  
(18:14) &lt;StephanR&gt;+1  
(18:14) &lt;copierrj&gt;+1  
(18:14) &lt;tfr4248&gt;Ok, thanks  
(18:14) &lt;tfr4248&gt;I take control of building the release version  
(18:14) &lt;StephanR&gt;Thanks  
(18:16) &lt;StephanR&gt;Next meeting 2022-07-13 17:00 ?  
(18:16) &lt;copierrj&gt;+1  
(18:16) &lt;StephanR&gt;+1  
(18:16) &lt;stenger&gt;+1  
(18:17) &lt;tfr4248&gt;I won't be available but please proceed without me  
(18:17) &lt;copierrj&gt;bye  
