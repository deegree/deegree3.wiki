# Meeting Minutes 2023-11-15

16:59:18 - stenger: Hi  
17:02:25 - tfr42: Hi  
17:05:04 - copierrj [~copierrj@2a02-a46b-5f64-1-3427-a7a3-b516-ea84.fixed6.kpn.net] hat den Raum betreten.  
17:05:11 - copierrj: hi  
17:06:09 - copierrj: ?  
17:06:10 - tfr42: Hi  
17:06:18 - tfr42: Please join  
17:06:19 - tfr42: https://meet.google.com/vmx-pnwu-aud  
17:09:28 - tfr42: Chatlog from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20231102  
17:09:34 - tfr42: Any open tasks?  
17:09:48 - tfr42: Bugfix release 3.5.3 was created  
17:10:19 - stenger: Topics for this meeting:  
17:10:52 - stenger: Status FOSSGIS 2024 in Hamburg, Germany  
17:11:39 - tfr42: Code Sprint Meeting in Essen, UPH  
17:12:49 - stenger: Pull requests in deegree3 repo  
17:14:36 - tfr42: Pull request for infrastructure https://github.com/deegree/infrastructure/pull/82  
17:14:49 - tfr42: Anything else?  
17:15:08 - tfr42: Shall we start with FOSSGIS conference 2024 in Hamburg?  
17:18:41 - stenger: deegree user meeting was submitted and currently the voting is in progress.  
17:19:12 - stenger: This is the link to vote for talks, workshops, user meetings etc.: https://pretalx.com/fossgis2024/p/voting/signup/  
17:20:04 - tfr42: +1  
17:20:12 - tfr42: everyone can vote!  
17:20:24 - tfr42: Next topic  
17:20:25 - tfr42: Code Sprint Meeting in Essen, UPH  
17:20:44 - tfr42: all information are collected in the wiki page  
17:20:45 - tfr42: https://github.com/deegree/deegree3/wiki/CodeSprint_20231130_UPH  
17:25:13 - tfr42: Request for funding sent to OSGeo Board  
17:25:13 - tfr42: https://lists.osgeo.org/pipermail/board/2023-November/013399.html  
17:25:34 - tfr42: Just a reminder  
17:26:02 - tfr42: we will start at 10 am on Thursday 30 of Nov.  
17:27:01 - tfr42: Please book a room soon  
17:27:20 - tfr42: Then let's continue with the PR for the Jenkins upgrade  
17:27:25 - tfr42: https://github.com/deegree/infrastructure/pull/82  
17:28:56 - copierrj: +1  
17:29:19 - stenger: +1  
17:30:30 - tfr42: +1  
17:30:31 - tfr42: merged  
17:33:52 - tfr42: https://github.com/deegree/infrastructure/issues/80  
17:42:08 - tfr42: Jenkins is upgraded  
17:42:16 - tfr42: update of plugins is running  
17:42:53 - tfr42: jenkins is rebooting for updating ...  
17:44:17 - tfr42: Jenkins is back and running  
17:44:24 - tfr42: https://buildserver.deegree.org  
17:44:24 - copierrj hat den Raum verlassen (Den Server verlassend: Client closed).  
17:44:42 - copierrj [~copierrj@2a02-a46b-5f64-1-3427-a7a3-b516-ea84.fixed6.kpn.net] hat den Raum betreten.  
17:44:42 - copierrj: https://github.com/deegree/deegree3/pull/1591  
17:44:43 - log-bot: deegree3#1591 Remove reference to 3.4 from README.md [website,documentation]  
17:44:43 - log-bot: deegree3#1591  copierrj wants to merge 1 commits (1 files) from copierrj:remove_3_4_readme  
17:44:43 - log-bot: deegree3#1591  build success at 2023-11-03 12:29 see https://buildserver.deegree.org/job/pull-request/job/PR-1591/2/display/redirect  
17:44:58 - stenger: +1  
17:45:20 - tfr42: +1  
17:45:24 - copierrj: +1  
17:45:49 - tfr42: merged  
17:48:54 - tfr42: https://github.com/deegree/deegree3/pull/1550  
17:48:55 - log-bot: deegree3#1550 Use targed gml namespace if boundedBy/geometry is in gml namespace [bug,WFS]  
17:48:55 - log-bot: deegree3#1550  dstenger wants to merge 1 commits (2 files) from lat-lon:fixUnboundGmlNamespace-1548  
17:48:55 - log-bot: deegree3#1550  build success at 2023-11-03 12:42 see https://buildserver.deegree.org/job/pull-request/job/PR-1550/14/display/redirect  
17:48:57 - tfr42: postponed  
17:49:14 - tfr42: conversation needs update, answer is missing  
17:50:39 - tfr42: https://github.com/deegree/deegree3/pull/1549 postponed  
17:50:39 - log-bot: deegree3#1549 Re-activate GitHub actions [enhancement,in progress,TMC discussion,CI and build]  
17:50:39 - log-bot: deegree3#1549  tfr42 wants to merge 2 commits (1 files) from deegree:tfr42-patch-1  
17:50:39 - log-bot: deegree3#1549  build success at 2023-11-03 12:52 see https://buildserver.deegree.org/job/pull-request/job/PR-1549/13/display/redirect  
17:51:17 - tfr42: also postponed  
17:53:11 - copierrj: https://github.com/deegree/deegree3/issues/1569  
17:53:11 - log-bot: deegree3#1569 Add support for JAXB3 or higher [modules]  
17:53:11 - log-bot: deegree3#1569  tfr42 opened this issue on 2023-08-29 10:45 * updated 2023-10-04 05:49 * 3 comments  
17:53:21 - copierrj: https://github.com/deegree/deegree3/issues/1464  
17:53:21 - log-bot: deegree3#1464 Preparing next release version (deegree web services 3.6) [needs discussion,TMC discussion]  
17:53:21 - log-bot: deegree3#1464  tfr42 opened this issue on 2023-02-01 17:35 * updated 2023-11-01 19:30 * 2 comments  
17:54:30 - tfr42: https://github.com/deegree/deegree3/pull/1452  
17:54:31 - log-bot: deegree3#1452 Enforce UTF-8 as platform encoding in unit tests [under review]  
17:54:31 - log-bot: deegree3#1452  KevinvdBosch wants to merge 1 commits (1 files) from IDgis:add_surefire_encoding  
17:54:31 - log-bot: deegree3#1452  build success at 2023-11-03 12:53 see https://buildserver.deegree.org/job/pull-request/job/PR-1452/32/display/redirect  
18:00:19 - stenger: +1  
18:00:20 - copierrj: +1  
18:02:57 - tfr42: +1  
18:03:05 - tfr42: merged  
18:03:37 - tfr42: Next meeting will be in person at UPH in Essen  
18:03:42 - stenger: +1  
18:03:55 - copierrj: +1  
18:04:40 - tfr42: Everyone can join the code sprint meeting by logging into this IRC chat  
18:05:45 - copierrj: bye  
18:05:50 - copierrj hat den Raum verlassen (Den Server verlassend: Client closed).  
18:07:57 - stenger: Bye