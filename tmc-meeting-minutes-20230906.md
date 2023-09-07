# Meeting Minutes 2023-09-06

17:00:01 - https://www.deegree.org (#deegree)  
17:00:39 - tfr: Hi  
17:00:49 - stenger: Hi  
17:02:16 - tfr42: https://meet.google.com/ptb-tasm-iat  
17:03:47 - julianzz98 [~julianzz9@p200300f85747f200cc0510058dbef5b9.dip0.t-ipconnect.de] hat den Raum betreten.  
17:07:58 - copierrj [~copierrj@2a02-a46b-5f64-1-e08a-6ebb-b561-fd94.fixed6.kpn.net] hat den Raum betreten.  
17:07:59 - tfr: We are still waiting for copierrj to join and to reach the quorum  
17:08:01 - copierrj: hi  
17:08:04 - tfr: hi  
17:08:16 - tfr: https://meet.google.com/ptb-tasm-iat  
17:08:34 - julianzz98: hi  
17:09:09 - tfr42: What is on our agenda for today?  
17:09:54 - tfr42: Any open tasks from last TMC meeting?  
17:10:24 - tfr42: https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230823  
17:12:51 - stenger: Next deegree code sprint  
17:13:10 - tfr: status of PR https://github.com/deegree/deegree3/pull/1550  
17:13:10 - log-bot: deegree3#1550 Use targed gml namespace if boundedBy/geometry is in gml namespace [bug,WFS]  
17:13:10 - log-bot: deegree3#1550  dstenger wants to merge 1 commits (2 files) from lat-lon:fixUnboundGmlNamespace-1548  
17:13:10 - log-bot: deegree3#1550  build success at 2023-08-25 00:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1550/7/display/redirect  
17:13:48 - stenger: PR requests in deegree-ogcapi and deegree3 repos  
17:13:53 - tfr: Short discussion about issue https://github.com/deegree/deegree3/issues/1569  
17:13:53 - log-bot: deegree3#1569 Add support for JAXB3 or higher [modules]  
17:13:53 - log-bot: deegree3#1569  tfr42 opened this issue on 2023-08-29 10:45 * updated 2023-08-30 18:31 * 2 comments  
17:14:19 - julianzz98: https://github.com/deegree/deegree3/pull/1572  
17:14:20 - log-bot: deegree3#1572 Fix FME-Server process provider template  
17:14:20 - log-bot: deegree3#1572  julianzz98 wants to merge 2 commits (1 files) from lat-lon:fixFMEServerProcessProviderTemplate-1545  
17:15:27 - julianzz98: Talk quickly about https://github.com/deegree/deegree3/issues/1492 ?  
17:15:27 - log-bot: deegree3#1492 Example template of type 'RemoteWMTS' contains invalid WMTS reference  [bug,console]  
17:15:27 - log-bot: deegree3#1492  lgoltz opened this issue on 2023-05-11 08:58 * updated 2023-08-09 15:31 * 2 comments  
17:17:13 - tfr: Ok, anything else?  
17:17:25 - tfr: If not, than let's start with  
17:17:36 - tfr: Next deegree code sprint  
17:19:19 - tfr42: We have to decide WHEN and WHERE to meet.  
17:21:29 - tfr42: Preferences to meet from Wednesday to Friday  
17:23:47 - stenger: Proposed dates which work for everyone attending today:  
17:23:47 - stenger: - 6.11. - 8.11  
17:23:48 - stenger: - 15.11. - 17.11. (preferred)  
17:25:09 - stenger: - 29.11 - 01.12.  
17:25:15 - tfr: I will set up a doodle for all of us  
17:25:20 - julianzz98: +1  
17:26:02 - tfr: We need to check where to meet. And to check the availability of the venue.  
17:26:41 - tfr: Also we need to check the money left from last meeting and the amount of funding we need  
17:26:47 - tfr: https://github.com/deegree/deegree3/wiki/deegree-budget-2023  
17:31:26 - tfr: I can ask for the selected dates if one of LinuxHotel or UPH in Essen are available  
17:31:43 - stenger: +1  
17:31:55 - julianzz98: +1  
17:35:05 - tfr: If there are any other venues you would like to propose please send your proposal to the mailing list (deegree-devel).  
17:35:41 - tfr: So, that we can decide next time.  
17:36:38 - tfr: next topic  
17:36:40 - tfr:  status of PR https://github.com/deegree/deegree3/pull/1550  
17:36:41 - log-bot: deegree3#1550 Use targed gml namespace if boundedBy/geometry is in gml namespace [bug,WFS]  
17:36:41 - log-bot: deegree3#1550  dstenger wants to merge 1 commits (2 files) from lat-lon:fixUnboundGmlNamespace-1548  
17:36:41 - log-bot: deegree3#1550  build success at 2023-08-25 00:03 see https://buildserver.deegree.org/job/pull-request/job/PR-1550/7/display/redirect  
17:37:25 - tfr: the PR still needs some more information  
17:37:28 - tfr: postponed  
17:37:52 - tfr: discussion about issue https://github.com/deegree/deegree3/issues/1569  
17:37:52 - log-bot: deegree3#1569 Add support for JAXB3 or higher [modules]  
17:37:52 - log-bot: deegree3#1569  tfr42 opened this issue on 2023-08-29 10:45 * updated 2023-08-30 18:31 * 2 comments  
17:38:20 - tfr: related PR https://github.com/deegree/deegree3/pull/1457  
17:38:21 - log-bot: deegree3#1457 NOT-MERGEABLE JAXB v3 [needs rebase,CI failing]  
17:38:21 - log-bot: deegree3#1457  KevinvdBosch wants to merge 4 commits (167 files) from IDgis:jaxb_v3  
17:38:21 - log-bot: deegree3#1457  build error at 2023-01-20 16:18 see https://buildserver.deegree.org/job/pull-request/job/PR-1457/1/display/redirect  
17:43:49 - tfr: it is still work in progress  
17:48:02 - copierrj: i'll inquire if progress is to be expected in the near future  
17:48:09 - julianzz98: https://github.com/deegree/deegree3/pull/1572  
17:48:10 - log-bot: deegree3#1572 Fix FME-Server process provider template  
17:48:10 - log-bot: deegree3#1572  julianzz98 wants to merge 2 commits (1 files) from lat-lon:fixFMEServerProcessProviderTemplate-1545  
17:48:10 - log-bot: deegree3#1572  build error at 2023-09-06 15:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1572/1/display/redirect  
17:48:11 - tfr: Ok, thanks  
17:48:29 - tfr: then next topic PR for deegree core:  
17:51:08 - tfr: Build job restartet  
17:51:10 - tfr: https://buildserver.deegree.org/view/Failing%20Jobs/job/pull-request/job/PR-1572/  
17:51:17 - tfr: https://buildserver.deegree.org/view/Failing%20Jobs/job/pull-request/job/PR-1572/2/  
17:51:21 - julianzz98: ok while we wait lets talk about https://github.com/deegree/deegree3/issues/1492  
17:51:21 - log-bot: deegree3#1492 Example template of type 'RemoteWMTS' contains invalid WMTS reference  [bug,console]  
17:51:21 - log-bot: deegree3#1492  lgoltz opened this issue on 2023-05-11 08:58 * updated 2023-08-09 15:31 * 2 comments  
17:54:21 - julianzz98: More WMTS suggestions are posted in the issue  
17:54:43 - julianzz98: preffered is a Web Mercator projection  
17:55:11 - julianzz98: EPSG:3857  
17:56:57 - tfr: +1  
17:57:15 - tfr: A PR for deegree OGCAPI:  
17:57:17 - tfr: https://github.com/deegree/deegree-ogcapi/pull/101  
17:57:17 - log-bot: deegree-ogcapi#101 Updated jenkinsfile to use build steps with JDK 11 as default [enhancement,build]  
17:57:18 - log-bot: deegree-ogcapi#101  tfr42 wants to merge 1 commits (2 files) from deegree:fix/Jenkinsfile  
17:57:18 - log-bot: deegree-ogcapi#101  build error at 2023-08-04 18:19 see https://buildserver.deegree.org/job/ogcapi-pr/job/fix%252FJenkinsfile/1/display/redirect  
17:57:18 - log-bot: deegree-ogcapi#101  build success at 2023-08-23 18:35 see https://buildserver.deegree.org/job/ogcapi-pr/job/PR-101/4/display/redirect  
17:59:15 - copierrj: +1  
18:00:03 - julianzz98: +1  
18:00:10 - stenger: +1  
18:01:25 - tfr: merged  
18:01:28 - tfr: Next meeting  
18:01:31 - tfr: in 2 weeks?  
18:01:51 - tfr: 2023-09-20  
18:01:54 - julianzz98: +1  
18:01:59 - tfr: 17h00-18h00?  
18:02:01 - tfr: +1  
18:02:11 - copierrj: +1  
18:02:14 - stenger: 0  
18:02:41 - tfr: Cool  
18:02:51 - julianzz98: https://github.com/deegree/deegree3/pull/1572  
18:02:56 - julianzz98: +1  
18:02:56 - tfr: +1  
18:02:57 - copierrj: +1  
18:03:02 - stenger: +1  
18:03:15 - copierrj: merged  
18:03:19 - tfr: Thanks  
18:03:48 - tfr: Talk to you in 2 weeks  
18:03:50 - copierrj: bye  
18:03:58 - julianzz98: bye  
18:04:00 - stenger: Bye