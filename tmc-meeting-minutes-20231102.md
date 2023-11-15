# Meeting Minutes 2023-11-02

16:59:23 - stenger: Hi  
17:01:06 - tfr: Hi  
17:01:26 - StephanR [~stephanr@ip-078-094-218-246.um19.pools.vodafone-ip.de] hat den Raum betreten.  
17:01:32 - StephanR: Hi  
17:01:39 - tfr: hi  
17:01:56 - StephanR: https://meet.google.com/zxu-bdiu-nht  
17:07:20 - copierrj [~copierrj@213-10-233-66.fixed.kpn.net] hat den Raum betreten.  
17:07:24 - copierrj: hi  
17:07:31 - StephanR: Hi  
17:07:32 - StephanR: https://meet.google.com/zxu-bdiu-nht  
17:08:07 - tfr: What is on our agenda for today?  
17:08:15 - tfr: Any open tasks from last meeting?  
17:08:28 - StephanR: Cahtlog from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20231018  
17:08:35 - stenger: Code sprint  
17:08:46 - stenger: deegree OGC API release and related issues  
17:09:15 - StephanR: Pull-Request for deegree3 repo  
17:10:19 - tfr: User meeting at FOSSGIS conference 2024 in Hamburg, Germany  
17:10:42 - tfr: Anything else?  
17:10:57 - tfr: Ok, let's start with the code sprint meeting  
17:13:41 - tfr: Unfortunately the UPH is fully booked on Wednesday. So the option is to meet on Thursday and Friday (optional on Saturday).  
17:21:10 - tfr: We can start on 10:00 AM on Thursday and work until 18:00 PM on Friday.  
17:21:55 - stenger: +1  
17:22:02 - copierrj: +1  
17:22:09 - StephanR: +1  
17:23:17 - tfr: Ok, I will try to do the reservation from Thursday until Friday  
17:24:48 - tfr: User meeting at the FOSSGIS conference 2024  
17:25:53 - tfr: I do propose to meet at the FOSSGIS 2024 and make a proposal  
17:29:21 - tfr: Anyone interessted to sign as a co-speaker?  
17:32:13 - julian_zz hat den Raum verlassen (Den Server verlassend: Client closed).  
17:32:24 - tfr: Volunteers are welcome, please send me a private message if you are interessted  
17:32:31 - julianzz98: OK  
17:32:41 - julianzz98: I might be interested 😁  
17:32:44 - tfr: +1  
17:32:48 - StephanR: +1  
17:33:21 - stenger: https://github.com/deegree/deegree-ogcapi/issues/100  
17:33:21 - log-bot: deegree-ogcapi#100 Requesting features with BBOX returns features outside BBOX [bug]  
17:33:21 - log-bot: deegree-ogcapi#100  dstenger opened this issue on 2023-07-12 13:39 * updated 2023-07-12 13:39 * 0 comments  
17:35:42 - tfr: shall be fixed for final version 1.3.0  
17:36:11 - tfr: the issues is labled for milestone 1.3  
17:37:04 - StephanR: https://github.com/deegree/deegree3/pull/1586  
17:37:05 - log-bot: deegree3#1586 Remove netty dependency [dependencies]  
17:37:05 - log-bot: deegree3#1586  copierrj wants to merge 1 commits (1 files) from deegree:remove_netty  
17:37:05 - log-bot: deegree3#1586  build success at 2023-10-18 16:20 see https://buildserver.deegree.org/job/pull-request/job/PR-1586/1/display/redirect  
17:37:37 - stenger: +1  
17:37:40 - StephanR: +1  
17:37:43 - copierrj: +1  
17:38:10 - copierrj: merged  
17:38:15 - tfr: +1  
17:38:54 - tfr: https://github.com/deegree/deegree3/pull/1590  
17:38:54 - log-bot: deegree3#1590 Upgrade Primefaces to latest bugfix version 13.0.2 [dependencies]  
17:38:54 - log-bot: deegree3#1590  tfr42 wants to merge 1 commits (1 files) from tfr42:fix/upgradePrimeFaces  
17:38:54 - log-bot: deegree3#1590  build success at 2023-11-02 08:27 see https://buildserver.deegree.org/job/pull-request/job/PR-1590/1/display/redirect  
17:39:45 - stenger: +1  
17:40:33 - tfr: https://github.com/primefaces/primefaces/releases  
17:40:53 - StephanR: +1  
17:40:57 - copierrj: +1  
17:41:26 - tfr: +1  
17:41:28 - copierrj: merged  
17:41:47 - copierrj: https://github.com/deegree/deegree3/pull/1562  
17:41:48 - log-bot: deegree3#1562 workaround for transformation from epsg:3857 with wrong results  
17:41:48 - log-bot: deegree3#1562  stempler wants to merge 1 commits (2 files) from stempler:gauss-test  
17:41:48 - log-bot: deegree3#1562  build success at 2023-10-23 15:18 see https://buildserver.deegree.org/job/pull-request/job/PR-1562/9/display/redirect  
17:43:10 - copierrj: +1  
17:43:15 - stenger: +1  
17:45:48 - julianzz98: +1  
17:48:17 - StephanR: +1  
17:48:47 - tfr: +1  
17:48:49 - StephanR: merged  
17:50:17 - julianzz98: https://github.com/deegree/deegree3/pull/1453  
17:50:17 - log-bot: deegree3#1453 Add new integration test for the deegree version response header default configuration [enhancement,CI and build,tests]  
17:50:17 - log-bot: deegree3#1453  julianzz98 wants to merge 2 commits (2 files) from lat-lon:updateIntegrationTestsSoapUI-8664  
17:50:17 - log-bot: deegree3#1453  build success at 2023-10-23 10:28 see https://buildserver.deegree.org/job/pull-request/job/PR-1453/33/display/redirect  
17:51:16 - tfr: +1  
17:51:18 - stenger: +1  
17:51:20 - julianzz98: +1  
17:51:30 - StephanR: +1  
17:52:04 - julianzz98: https://github.com/deegree/deegree3/pull/1589  
17:52:05 - log-bot: deegree3#1589 Support combination of parameter 'skipReferenceCheck=true' and 'dryRun=true' for the GmlLoader [enhancement,tools]  
17:52:05 - log-bot: deegree3#1589  julianzz98 wants to merge 1 commits (4 files) from lat-lon:dryRunSkipReferences-9142  
17:52:05 - log-bot: deegree3#1589  build success at 2023-10-31 18:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1589/1/display/redirect  
17:52:14 - julianzz98: SORRY  
17:52:18 - copierrj: +1 (for previous pr)  
17:52:25 - StephanR: merged  
17:52:33 - julianzz98: https://github.com/deegree/deegree3/pull/1589  
17:54:47 - tfr: +1  
17:54:47 - stenger: +1  
17:55:04 - StephanR: +1  
17:55:10 - copierrj: +1  
17:55:36 - julianzz98: +1  
17:56:05 - StephanR: merged  
17:57:12 - tfr: 2 issues for discussion  
17:57:14 - tfr: https://github.com/deegree/deegree3/issues/1577  
17:57:14 - log-bot: deegree3#1577 CLOSED Issue: gml:Arc in surface gives error [question]  
17:57:14 - log-bot: deegree3#1577  johan974 opened this issue on 2023-09-22 13:58 * updated 2023-10-18 08:28 * 1 comments  
17:57:30 - tfr: https://github.com/deegree/deegree3/issues/1574  
17:57:30 - log-bot: deegree3#1574 CLOSED Can a gml😛olygon contain an gml:arc?  [question]  
17:57:30 - log-bot: deegree3#1574  johan974 opened this issue on 2023-09-15 13:12 * updated 2023-10-17 18:09 * 1 comments  
18:07:29 - tfr: the outcome of our discussion was that we keep the 2 issues closed. In case of an actual bug a new issue shall be opened.  
18:07:40 - StephanR: +1  
18:07:43 - tfr: +1  
18:07:45 - copierrj: +1  
18:07:50 - julianzz98: +1  
18:07:56 - tfr: A reminder  
18:07:57 - tfr: https://github.com/deegree/deegree3/issues/1365  
18:07:57 - log-bot: deegree3#1365 CLOSED Announcement for End of Community Support for deegree 3.4.x  [TMC discussion,website,documentation,wiki]  
18:07:57 - log-bot: deegree3#1365  tfr42 opened this issue on 2022-07-26 15:58 * updated 2023-11-01 16:02 * 7 comments  
18:10:01 - tfr: the end of live date has been reached on 27th Oct 2023 for the 3.4 line. Announcement has been sent to the mailing lists  
18:11:41 - tfr: Task to remove the label from README.md for Maintenance (3.4)  
18:12:09 - tfr: Also to move the 3.4 download to archive section on the website Download  
18:12:28 - StephanR: +1  
18:12:34 - stenger: +1  
18:12:53 - tfr: +1  
18:13:30 - julianzz98: +1  
18:15:44 - tfr: Shall we prepare a bugfix 3.5.3 release?  
18:15:45 - copierrj: +1  
18:15:47 - stenger: +1  
18:15:49 - julianzz98: +1  
18:15:49 - tfr: +1  
18:15:50 - StephanR: +1  
18:16:19 - tfr: Ok, thanks. Any volunteer for releasing?  
18:17:51 - tfr: I can do it.  
18:18:55 - tfr: Next TMC meeting 15th of Nov 1700-1800?  
18:19:02 - StephanR: +1  
18:19:04 - stenger: +1  
18:19:05 - julianzz98: +2  
18:19:09 - tfr: +1  
18:19:12 - copierrj: +1  
18:19:34 - julianzz98 hat den Raum verlassen (Den Server verlassend: Client closed).  
18:19:45 - stenger: Bye  
18:19:45 - copierrj: bye