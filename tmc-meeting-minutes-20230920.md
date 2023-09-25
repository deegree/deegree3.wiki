# Meeting Minutes 2023-09-20  

16:59:12 - julianzz98: hello  
17:01:05 - tfr42: hello  
17:03:21 - copierrj: hi  
17:03:30 - tfr: hi  
17:04:23 - tfr: Please join https://meet.google.com/zbs-otjo-igo  
17:04:58 - tfr: What is on our agenda for today?  
17:06:05 - julianzz98: https://github.com/deegree/deegree3/pull/1573  
17:06:06 - log-bot: deegree3#1573 Fix dryRun in GmlLoader  
17:06:06 - log-bot: deegree3#1573  lgoltz wants to merge 1 commits (2 files) from lat-lon:fi🤣ryRunInGmlLoader-9142  
17:06:06 - log-bot: deegree3#1573  build success at 2023-09-12 07:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1573/1/display/redirect  
17:06:39 - copierrj: https://github.com/deegree/deegree3/pull/1457  
17:06:39 - log-bot: deegree3#1457 NOT-MERGEABLE JAXB v3 [needs rebase,CI failing]  
17:06:39 - log-bot: deegree3#1457  KevinvdBosch wants to merge 4 commits (167 files) from IDgis:jaxb_v3  
17:06:39 - log-bot: deegree3#1457  build error at 2023-01-20 16:18 see https://buildserver.deegree.org/job/pull-request/job/PR-1457/1/display/redirect  
17:07:01 - tfr: Any open tasks from last TMC meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20230906 ?  
17:08:02 - tfr: Current status of preparation for the code sprint in November  
17:09:47 - tfr: Shall we start with the organisation of the code sprint 2023?  
17:13:32 - tfr: There is a doodle poll available  
17:13:34 - tfr: https://nuudel.digitalcourage.de/qNqJQW6eTFMTzohK  
17:13:47 - tfr: please enter you availability.  
17:14:46 - tfr: E-mail has been sent to LinuxHotel and UPH asking for rooms available.  
17:16:46 - tfr: The given dates are:  
17:16:48 - tfr: 1) week 6th of Nov - 11th of Nov  
17:16:50 - tfr: 2) week 13th of Nov - 18th of Nov  
17:16:52 - tfr: 3) week 27th of Nov - 2nd of Dec  
17:17:31 - tfr: Please feel free to propose a venue where we can meet.  
17:25:12 - tfr: Let's continue with our open actions  
17:25:32 - tfr:  https://github.com/deegree/deegree3/pull/1457  
17:25:32 - log-bot: deegree3#1457 NOT-MERGEABLE JAXB v3 [needs rebase,CI failing]  
17:25:32 - log-bot: deegree3#1457  KevinvdBosch wants to merge 4 commits (167 files) from IDgis:jaxb_v3  
17:25:32 - log-bot: deegree3#1457  build error at 2023-01-20 16:18 see https://buildserver.deegree.org/job/pull-request/job/PR-1457/1/display/redirect  
17:27:01 - tfr: Main goal is to figure out how to deal with the maven JAXB plugin and the custom resolver.  
17:30:18 - tfr: That's one of the main activities for code sprint.  
17:33:59 - tfr: Regarding the support of JDK 17 there is a preview with current deegree WAR on JDK 17 with Tomcat 10.1.x  
17:34:01 - tfr: https://github.com/deegree/deegree3/issues/1401  
17:34:02 - log-bot: deegree3#1401 Add support for Tomcat 10.0 and 10.1  [contributions welcome,dependencies]  
17:34:02 - log-bot: deegree3#1401  tfr42 opened this issue on 2022-09-22 19:31 * updated 2023-08-27 15:30 * 3 comments  
17:34:18 - tfr: A docker image with deegree webservices 3.5.2 on Tomcat 10.1 with JDK 17 is available for testing on hub.docker.com:  
17:34:20 - tfr: docker pull tfr42/deegree:3.5-jdk17-tomcat10  
17:42:40 - tfr: https://github.com/deegree/deegree3/pull/1573  
17:42:40 - log-bot: deegree3#1573 Fix dryRun in GmlLoader [bug,tools]  
17:42:41 - log-bot: deegree3#1573  lgoltz wants to merge 1 commits (2 files) from lat-lon:fi🤣ryRunInGmlLoader-9142  
17:42:41 - log-bot: deegree3#1573  build success at 2023-09-12 07:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1573/1/display/redirect  
17:44:39 - copierrj: +1  
17:44:45 - tfr: +1  
17:44:47 - julianzz98: +1  
17:45:02 - copierrj: merged  
17:45:12 - julianzz98: https://github.com/deegree/deegree3/issues/1248  
17:45:12 - log-bot: deegree3#1248 Reevaluate the use of log4j within the deegree project [TMC discussion,dependencies]  
17:45:12 - log-bot: deegree3#1248  copierrj opened this issue on 2021-12-15 17:45 * updated 2022-06-01 16:02 * 5 comments  
17:46:06 - tfr: shall be part of 3.6 release - https://github.com/deegree/deegree3/issues/1464  
17:46:06 - log-bot: deegree3#1464 Preparing next release version (deegree web services 3.6) [needs discussion,TMC discussion]  
17:46:06 - log-bot: deegree3#1464  tfr42 opened this issue on 2023-02-01 17:35 * updated 2023-08-29 10:46 * 2 comments  
17:48:07 - tfr: How shall we deal with the PR regarding batik?  
17:48:10 - tfr: https://github.com/deegree/deegree3/pull/1568  
17:48:10 - log-bot: deegree3#1568 NOT-MERGEABLE Bump org.apache.xmlgraphics:batik-transcoder from 1.14 to 1.17 [dependencies]  
17:48:10 - log-bot: deegree3#1568  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.apache.xmlgraphics-batik-transcoder-1.17  
17:48:10 - log-bot: deegree3#1568  build error at 2023-09-06 17:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1568/3/display/redirect  
17:48:12 - tfr: https://github.com/deegree/deegree3/pull/1567  
17:48:12 - log-bot: deegree3#1567 NOT-MERGEABLE Bump org.apache.xmlgraphics:batik-bridge from 1.14 to 1.17 [dependencies]  
17:48:16 - log-bot: deegree3#1567  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.apache.xmlgraphics-batik-bridge-1.17  
17:48:16 - tfr: https://github.com/deegree/deegree3/pull/1566  
17:48:19 - log-bot: deegree3#1567  build success at 2023-09-06 17:42 see https://buildserver.deegree.org/job/pull-request/job/PR-1567/3/display/redirect  
17:48:22 - log-bot: deegree3#1566 NOT-MERGEABLE Bump org.apache.xmlgraphics:batik-script from 1.14 to 1.17 [dependencies]  
17:48:25 - log-bot: deegree3#1566  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/org.apache.xmlgraphics-batik-script-1.17  
17:48:28 - log-bot: deegree3#1566  build success at 2023-09-06 17:53 see https://buildserver.deegree.org/job/pull-request/job/PR-1566/3/display/redirect  
17:56:56 - tfr: Instead of merging the 3 PR we shall prepare a one PR containing the upgrade from batik 1.14 to 1.17.  
17:57:07 - tfr: Any volunteers?  
17:59:41 - copierrj: https://github.com/deegree/deegree3/pull/1575  
17:59:42 - log-bot: deegree3#1575 Bump org.apache.xmlgraphics:batik-* from 1.14 to 1.17  
17:59:42 - log-bot: deegree3#1575  copierrj wants to merge 6 commits (1 files) from deegree:batik  
18:00:19 - tfr: Ok, let's postpone this PR for next TMC meeting.  
18:00:37 - tfr: Next TMC meeting?  
18:00:46 - tfr: In 2 weeks same time?  
18:01:18 - tfr: 4th of Oct 17h00-18h00  
18:01:20 - copierrj: +1  
18:01:23 - tfr: +1  
18:01:23 - julianzz98: +1  
18:01:58 - tfr: Ok, thanks you and talk to you in 2 weeks  
18:02:05 - julianzz98: see you, bye!  
18:02:08 - copierrj: bye  
