# Meeting Minutes 2025-04-16

(17:00) &lt;StephanR&gt;Hi  
(17:00) &lt;dstenger&gt;Hi  
(17:00) &lt;julianzz98&gt;hi  
(17:00) &lt;StephanR&gt;https://meet.google.com/nhd-phdu-tzs  
(17:02) &lt;julianzz98&gt;Google meets is still loading...  
(17:06) &lt;dstenger&gt;Hello everyone, welcome to the TMC meeting!  
(17:06) &lt;dstenger&gt;Are there any left overs from last meeting?  
(17:07) &lt;StephanR&gt;Meeting minutes from last meeting available at https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250402  
(17:09) &lt;dstenger&gt;Last time, we discuessed to go through all issues/ PRs of milestone 3.6: https://github.com/deegree/deegree3/milestone/68  
(17:09) &lt;StephanR&gt;Infrastructure pull request for ogcri updates already implemented https://github.com/deegree/infrastructure/pull/104  
(17:10) &lt;dstenger&gt;Any topics for this meeting?  
(17:10) &lt;dstenger&gt;Status of reference implementations  
(17:12) - copierrj joined  
(17:12) &lt;copierrj&gt;hi  
(17:12) &lt;StephanR&gt;https://meet.google.com/nhd-phdu-tzs  
(17:12) &lt;StephanR&gt;Hi  
(17:14) &lt;tfr42&gt;PR for infrastructure https://github.com/deegree/infrastructure/pull/105  
(17:15) &lt;StephanR&gt;Any other topics ?  
(17:15) &lt;dstenger&gt;Lets start with status of reference implementations  
(17:16) &lt;StephanR&gt;see infrastructure pr https://github.com/deegree/infrastructure/pull/104  
(17:17) &lt;dstenger&gt;New URLs:  
(17:17) &lt;dstenger&gt;- https://cite.deegree.org/deegree-webservices/  
(17:17) &lt;dstenger&gt;- https://cite.deegree.org/deegree-ogcapi/datasets/kitaeinrichtung  
(17:18) &lt;copierrj&gt;+1  
(17:18) &lt;StephanR&gt;+1  
(17:18) &lt;tfr42&gt;+1  
(17:19) &lt;dstenger&gt;+1  
(17:19) &lt;julianzz98&gt;+1  
(17:19) &lt;copierrj&gt;merged  
(17:19) &lt;copierrj&gt;https://github.com/deegree/infrastructure/pull/105  
(17:20) &lt;tfr42&gt;Important upgrade of Nexus and Jenkins  
(17:20) &lt;StephanR&gt;We are palning to update the demo instances as discussed at laste meetin before the next tmc meeting.  
(17:20) &lt;copierrj&gt;+1  
(17:20) &lt;dstenger&gt;+1  
(17:20) &lt;StephanR&gt;+1  
(17:20) &lt;tfr42&gt;+1  
(17:21) &lt;copierrj&gt;merged  
(17:23) &lt;dstenger&gt;Then let's talk about issues/PRs of milestone 3.6: https://github.com/deegree/deegree3/milestone/68  
(17:23) &lt;dstenger&gt;https://github.com/deegree/deegree3/pull/1728 and https://github.com/deegree/deegree3/pull/1726  
(17:23) &lt;log-bot&gt;deegree3#1728 Enhance SqlFeatureStoreConfigCreator to apply useRefDataProps to complex xml elements (3.6) [enhancement,tools]  
(17:23) &lt;log-bot&gt;deegree3#1728  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/ignoreXSElementDeclaration-9914-3.6  
(17:23) &lt;log-bot&gt;deegree3#1728  build success at 2025-04-10 18:23 see https://buildserver.deegree.org/job/pull-request/job/PR-1728/19/display/redirect  
(17:23) &lt;log-bot&gt;deegree3#1726 Enhance SqlFeatureStoreConfigCreator to apply useRefDataProps to complex xml elements (3.5) [enhancement,tools]  
(17:23) &lt;log-bot&gt;deegree3#1726  lgoltz wants to merge 1 commits (2 files) from lat-lon:fix/ignoreXSElementDeclaration-9914  
(17:23) &lt;log-bot&gt;deegree3#1726  build success at 2025-04-03 12:38 see https://buildserver.deegree.org/job/pull-request/job/PR-1726/14/display/redirect  
(17:27) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/1727  
(17:27) &lt;log-bot&gt;deegree3#1727 Apply useRefDataProps=true to substitution [enhancement,tools]  
(17:27) &lt;log-bot&gt;deegree3#1727  lgoltz opened this issue on 2024-08-06 08:14 * updated 2024-08-06 08:14 * 0 comments  
(17:29) &lt;julianzz98&gt;Why is this issue marked as enhancement, when, as I understand, its more like a "bug"?  
(17:30) &lt;StephanR&gt;Regarding the issue of jenkins: WARNING h.i.i.InstallUncaughtExceptionHandler#handleException: Caught unhandled exception with ID d139a7d3-1c2e-4334-a604-feda6ed72e34  
(17:30) &lt;StephanR&gt;jenkins-1  | java.lang.AbstractMethodError: Receiver class hudson.plugins.audit_trail.AuditTrailFilter does not define or inherit an implementation of the resolved method 'abstract boolean handle(jakarta.servlet.http.HttpServletRequest, jakarta.servlet.http.HttpServletResponse)' of interface jenkins.util.HttpServletFilter.  
(17:33) &lt;StephanR&gt;artifactId=audit-trail  
(17:33) &lt;StephanR&gt;groupId=org.jenkins-ci.plugins  
(17:33) &lt;StephanR&gt;version=393.v6a_3d1e251274  
(17:36) &lt;StephanR&gt;touched the file to disable the plugin  
(17:36) &lt;StephanR&gt;-la /opt/jenkins/jenkins-home/plugins/aud*  
(17:36) &lt;StephanR&gt;-rw-r--r-- 1 reichhelm tmc 104702 Oct 31 11:58 /opt/jenkins/jenkins-home/plugins/audit-trail.bak  
(17:36) &lt;StephanR&gt;-rw-r--r-- 1 reichhelm tmc 104669 Mar 17 15:50 /opt/jenkins/jenkins-home/plugins/audit-trail.jpi  
(17:36) &lt;StephanR&gt;-rw-r--r-- 1 reichhelm tmc      0 Apr 16 17:34 /opt/jenkins/jenkins-home/plugins/audit-trail.jpi.disabled  
(17:36) &lt;dstenger&gt;https://download.deegree.org/documentation/3.5.11/html/#_usage_of_option_userefdataprops  
(17:39) &lt;julianzz98&gt;https://github.com/deegree/deegree3/issues/1727  
(17:40) &lt;dstenger&gt;Let's vote for https://github.com/deegree/deegree3/pull/1728 and https://github.com/deegree/deegree3/pull/1726  
(17:40) &lt;dstenger&gt;+1  
(17:40) &lt;copierrj&gt;+1  
(17:40) &lt;tfr42&gt;+1  
(17:41) &lt;StephanR&gt;+  
(17:41) &lt;StephanR&gt;+1  
(17:41) &lt;julianzz98&gt;+1  
(17:41) &lt;copierrj&gt;both merged  
(17:42) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1799  
(17:42) &lt;log-bot&gt;deegree3#1799 NOT-MERGEABLE Upgraded slf4j to latest bugfix version and maven plugins [dependencies,CI and build]  
(17:42) &lt;log-bot&gt;deegree3#1799  lgoltz wants to merge 3 commits (1 files) from lat-lon:fix/upgradeDependencies-3.6-XPLANBOX-3568  
(17:42) &lt;log-bot&gt;deegree3#1799  build success at 2025-04-10 17:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1799/8/display/redirect  
(17:42) &lt;dstenger&gt;+1  
(17:42) &lt;tfr42&gt;+1  
(17:42) &lt;copierrj&gt;+1  
(17:43) &lt;StephanR&gt;+1  
(17:43) &lt;copierrj&gt;merged  
(17:43) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1805 and https://github.com/deegree/deegree3/pull/1806  
(17:43) &lt;log-bot&gt;deegree3#1805 Added http notation to EPSG:5554,5555,5556 (3.6) [crs]  
(17:43) &lt;log-bot&gt;deegree3#1805  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/addHttpUrlForEpsg5554_5555_5556-343-6.0  
(17:43) &lt;log-bot&gt;deegree3#1805  build success at 2025-04-14 15:08 see https://buildserver.deegree.org/job/pull-request/job/PR-1805/1/display/redirect  
(17:43) &lt;log-bot&gt;deegree3#1806 Added http notation to EPSG:5554,5555,5556 (3.5) [crs]  
(17:43) &lt;log-bot&gt;deegree3#1806  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/addHttpUrlForEpsg5554_5555_5556-343-3.5  
(17:43) &lt;log-bot&gt;deegree3#1806  build success at 2025-04-14 15:19 see https://buildserver.deegree.org/job/pull-request/job/PR-1806/1/display/redirect  
(17:43) &lt;dstenger&gt;+1  
(17:44) &lt;copierrj&gt;+1  
(17:44) &lt;tfr42&gt;+1  
(17:44) &lt;StephanR&gt;+1  
(17:44) &lt;julianzz98&gt;+1  
(17:45) &lt;tfr42&gt;+1  
(17:46) &lt;copierrj&gt;merged  
(17:46) &lt;dstenger&gt;Let's continue with https://github.com/deegree/deegree3/pull/1758 and https://github.com/deegree/deegree3/pull/1757  
(17:46) &lt;log-bot&gt;deegree3#1758 NOT-MERGEABLE Fix recognization of deprecated FeatureCollections in deegree (3.6) [tests failing,CI failing,tools,core]  
(17:46) &lt;log-bot&gt;deegree3#1758  lgoltz wants to merge 3 commits (18 files) from lat-lon:feature/recognitionDeprecatedTypes-3.6-10004-1752  
(17:46) &lt;log-bot&gt;deegree3#1758  build error at 2025-04-10 17:37 see https://buildserver.deegree.org/job/pull-request/job/PR-1758/16/display/redirect  
(17:46) &lt;log-bot&gt;deegree3#1757 NOT-MERGEABLE Fix recognization of deprecated FeatureCollections in deegree (3.5) [tools,core]  
(17:46) &lt;log-bot&gt;deegree3#1757  lgoltz wants to merge 3 commits (17 files) from lat-lon:feature/recognitionDeprecatedTypes-3.5-10004-1752  
(17:46) &lt;log-bot&gt;deegree3#1757  build success at 2025-04-03 12:07 see https://buildserver.deegree.org/job/pull-request/job/PR-1757/11/display/redirect  
(17:48) &lt;tfr42&gt;Let's postpone it until build job finished  
(17:48) &lt;dstenger&gt;Let's continue with https://github.com/deegree/deegree3/pull/1731 and https://github.com/deegree/deegree3/pull/1729  
(17:49) &lt;log-bot&gt;deegree3#1731 Added calculation of the bounding box across multiple geometry columns for PostgreSQL (3.6) [enhancement,WFS]  
(17:49) &lt;log-bot&gt;deegree3#1731  lgoltz wants to merge 2 commits (6 files) from lat-lon:feature/calvEnvelopeMultipleBbox-9727-30-3.6  
(17:49) &lt;log-bot&gt;deegree3#1731  build success at 2025-04-10 18:08 see https://buildserver.deegree.org/job/pull-request/job/PR-1731/21/display/redirect  
(17:49) &lt;log-bot&gt;deegree3#1729 Added calculation of the bounding box across multiple geometry columns for PostgreSQL (3.5) [enhancement,needs discussion]  
(17:49) &lt;log-bot&gt;deegree3#1729  julianzz98 wants to merge 2 commits (6 files) from lat-lon:feature/calvEnvelopeMultipleBbox-9727-30  
(17:49) &lt;log-bot&gt;deegree3#1729  build success at 2025-04-03 12:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1729/15/display/redirect  
(17:51) &lt;dstenger&gt;There was a similar discussion in https://github.com/deegree/deegree3/pull/1732  
(17:51) &lt;log-bot&gt;deegree3#1732 Enhance bbox requests without geometry property to consider all geometry properties (3.6) [enhancement,needs discussion,breaking]  
(17:51) &lt;log-bot&gt;deegree3#1732  lgoltz wants to merge 1 commits (13 files) from lat-lon:feature/multipleGeomProperties-9885-32-3.6  
(17:51) &lt;log-bot&gt;deegree3#1732  build success at 2025-04-10 17:52 see https://buildserver.deegree.org/job/pull-request/job/PR-1732/20/display/redirect  
(18:06) - copierrj quit (Quit: Client closed)  
(18:06) - copierrj joined  
(18:09) &lt;copierrj&gt;After some discussion the TMC concluded that this change in behavior (= how deegree deals with multiple geometry attributes) is sensible but might result in surprising (to the user) results. Therefore we would like to put this change behind a tunable parameter.  
(18:11) &lt;copierrj&gt;In this backport we would expect the default value of this tunable to be false.  
(18:13) &lt;dstenger&gt;Same applies to https://github.com/deegree/deegree3/pull/1730 and https://github.com/deegree/deegree3/pull/1732  
(18:13) &lt;log-bot&gt;deegree3#1730 Enhance bbox requests without geometry property to consider all geometry properties (3.5) [enhancement]  
(18:13) &lt;log-bot&gt;deegree3#1730  lgoltz wants to merge 1 commits (13 files) from lat-lon:feature/multipleGeomProperties-9885-32  
(18:13) &lt;log-bot&gt;deegree3#1730  build success at 2025-04-03 12:18 see https://buildserver.deegree.org/job/pull-request/job/PR-1730/13/display/redirect  
(18:13) &lt;log-bot&gt;deegree3#1732 Enhance bbox requests without geometry property to consider all geometry properties (3.6) [enhancement,needs discussion,breaking]  
(18:13) &lt;log-bot&gt;deegree3#1732  lgoltz wants to merge 1 commits (13 files) from lat-lon:feature/multipleGeomProperties-9885-32-3.6  
(18:13) &lt;log-bot&gt;deegree3#1732  build success at 2025-04-10 17:52 see https://buildserver.deegree.org/job/pull-request/job/PR-1732/20/display/redirect  
(18:14) &lt;tfr42&gt;Build for Fix recognization of deprecated FeatureCollections in deegree (3.6) (#1758) still fails https://buildserver.deegree.org/view/All/job/pull-request/view/change-requests/job/PR-1758/  
(18:23) &lt;tfr42&gt;I would like to build a new bugfix version 3.5.12 with the PR we have included today  
(18:23) &lt;copierrj&gt;+1  
(18:23) &lt;tfr42&gt;+1  
(18:23) &lt;dstenger&gt;+1  
(18:23) &lt;StephanR&gt;+1  
(18:23) &lt;julianzz98&gt;+1  
(18:25) &lt;tfr42&gt;I will prepare the bugfix version  
(18:25) &lt;tfr42&gt;All other open PR marked fot 3.5.12 have been moved to 3.5.13  
(18:26) &lt;tfr42&gt;They still need to be discussed  
(18:27) &lt;tfr42&gt;#1757 Fix recognization of deprecated FeatureCollections in deegree (3.5)  
(18:27) &lt;tfr42&gt;#1730 Enhance bbox requests without geometry property to consider all geometry properties (3.5)  
(18:27) &lt;tfr42&gt;#1729 Added calculation of the bounding box across multiple geometry columns for PostgreSQL (3.5)  
(18:27) &lt;tfr42&gt;Next TMC meeting?  
(18:28) &lt;copierrj&gt;2025-04-30?  
(18:30) &lt;tfr42&gt;15:00 CEST  
(18:32) &lt;copierrj&gt;let's do the regular time: 17:00h?  
(18:32) &lt;StephanR&gt;+1  
(18:32) &lt;copierrj&gt;+1  
(18:32) &lt;tfr42&gt;Yes, w stay with the regular schedule and time  
(18:32) &lt;tfr42&gt;+1  
(18:32) &lt;dstenger&gt;0  
(18:33) &lt;tfr42&gt;Ok, thank you and talk to you soon...  
(18:35) &lt;julianzz98&gt;+1  
(18:35) &lt;tfr42&gt;bye  
(18:35) &lt;julianzz98&gt;bye  
(18:35) &lt;copierrj&gt;bye  
