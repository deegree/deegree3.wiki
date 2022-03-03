# TMC Meeting Minutes 2022-03-02

```text
2022-03-02 17:01:47     tfr42   hi
2022-03-02 17:02:50     copierrj        hi
2022-03-02 17:04:35     tfr42   https://meet.google.com/fxh-mtja-vtj
2022-03-02 17:04:55     tfr42   Chat log of last TMC meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220216
2022-03-02 17:07:12     tfr42   What's on our agenda for today?
2022-03-02 17:09:33     copierrj        nothing left to talk about from the last meeting i think
2022-03-02 17:09:39     copierrj        PRs?
2022-03-02 17:09:49     tfr42   Code sprint for release 3.5
2022-03-02 17:10:04     tfr42   PR for ogcapi
2022-03-02 17:10:13     stenger OGC compliance renewal
2022-03-02 17:10:32     tfr42   release 3.5
2022-03-02 17:11:17     tfr42   That's it
2022-03-02 17:11:30     tfr42   Let's start with
2022-03-02 17:11:31     tfr42   OGC compliance renewal
2022-03-02 17:12:16     tfr42   Renewal has been done until May 2022
2022-03-02 17:12:18     stenger https://github.com/deegree/deegree3/issues/1282
2022-03-02 17:12:27     stenger https://github.com/deegree/deegree3/issues/1283
2022-03-02 17:14:20     tfr42   Both issues require some more analysis and also code changes
2022-03-02 17:14:47     stenger We will take care of it.
2022-03-02 17:15:05     tfr42   Next topic
2022-03-02 17:15:11     copierrj        issue 1282 is pretty similar to INSPIRE related issues we fixed recently
2022-03-02 17:15:25     tfr42   Code sprint for release 3.5  and releasing version 3.5
2022-03-02 17:23:34     tfr42   Open issues are documented in issue https://github.com/deegree/deegree3/issues/1120
2022-03-02 17:23:57     tfr42   There are still some open issues where contributions are welcome
2022-03-02 17:31:05     -->     StephanR (~stephanr@ip-062-143-080-028.um16.pools.vodafone-ip.de) hat den Kanal #deegree betreten
2022-03-02 17:31:27     stenger https://meet.google.com/fxh-mtja-vtj
2022-03-02 17:31:32     tfr42   The plan is to meet in person this year and prepare release 3.5
2022-03-02 17:32:00     StephanR        Hi
2022-03-02 17:32:27     tfr42   The code sprint for release 3.5 may take place after easter holidays this year
2022-03-02 17:32:30     copierrj        https://meet.google.com/fxh-mtja-vtj
2022-03-02 17:37:00     tfr42   Code sprint shall be at least 3 days, from Thursday to Saturday
2022-03-02 17:37:30     tfr42   I will setup a doodle for it
2022-03-02 17:40:41     tfr42   Ok, then let's continue with the PR
2022-03-02 17:41:02     tfr42   Let's start with deegree-ogcapi
2022-03-02 17:41:29     tfr42   https://github.com/deegree/deegree-ogcapi/pull/18
2022-03-02 17:42:07     tfr42   This PR prepares the pipeline to be executed by Jenkins in a multibranch pipeline job
2022-03-02 17:50:05     tfr42   I do propose to allow changes to the pipeline only from a repository under the control of the deegree organisation (TMC members).
2022-03-02 17:50:37     tfr42   Thus PR 18 has to be created within repo https://github.com/deegree/deegree-ogcapi
2022-03-02 17:51:43     stenger +1
2022-03-02 17:52:45     StephanR        +1
2022-03-02 17:52:48     copierrj        +1
2022-03-02 17:52:56     tfr42   +1
2022-03-02 17:53:28     tfr42   I will close PR #18 and create a new one from the deegree-ogcapi repo
2022-03-02 17:54:19     tfr42   Shall we continue with PR for deegree?
2022-03-02 17:54:26     stenger https://github.com/deegree/deegree3/pull/1280
2022-03-02 17:57:04     copierrj        +1
2022-03-02 17:57:06     stenger +1
2022-03-02 17:57:08     StephanR        +1
2022-03-02 17:57:10     tfr42   +1
2022-03-02 17:57:26     copierrj        merged
2022-03-02 17:58:06     stenger https://github.com/deegree/deegree3/pull/1181
2022-03-02 18:11:36     copierrj        +1
2022-03-02 18:11:47     stenger +1
2022-03-02 18:12:22     StephanR        +1 but it would be nice to add all possible sql dialect as an optional dependency
2022-03-02 18:12:37     tfr42   +1 (proposing a follow-up PR adding the "optional" tag to all the three sql dialects)
2022-03-02 18:12:55     copierrj        merged
2022-03-02 18:14:04     stenger https://github.com/deegree/deegree3/pull/1090
2022-03-02 18:19:43     tfr42   postponed, requires changes
2022-03-02 18:22:41     tfr42   Creating a bug fix release 3.4.26?
2022-03-02 18:22:47     copierrj        +1
2022-03-02 18:22:49     tfr42   +1
2022-03-02 18:23:02     stenger +1
2022-03-02 18:23:13     StephanR        +1
2022-03-02 18:25:07     tfr42   I will prepare a release version
2022-03-02 18:25:14     tfr42   Next TMC meeting
2022-03-02 18:26:02     copierrj        16th of march 17:00h?
2022-03-02 18:26:05     tfr42   +1
2022-03-02 18:26:07     stenger +1
2022-03-02 18:26:18     copierrj        +1
2022-03-02 18:26:29     StephanR        +1
2022-03-02 18:28:08     copierrj        bye
2022-03-02 18:28:11     tfr42   bye
2022-03-02 18:28:15     StephanR        bye
2022-03-02 18:28:15     <--     copierrj (~copierrj@83-161-242-166.ip.xs4all.nl) hat den IRC verlassen (Quit: Client closed)
2022-03-02 18:28:35     stenger bye
2022-03-02 18:28:45     <--     stenger (~stenger@2a0a-a543-c802-0-e8-d843-27f9-a27d.ipv6dyn.netcologne.de) hat den IRC verlassen (Quit: Client closed)
2022-03-02 18:28:59     <--     StephanR (~stephanr@ip-062-143-080-028.um16.pools.vodafone-ip.de) hat den IRC verlassen (Quit: Nettalk6 - www.ntalk.de)
```

Bare copy taken from the weechat log. 
