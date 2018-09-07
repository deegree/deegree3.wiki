# TMC Meeting Minutes 2018-09-07

```
[11:00] <tfr42> Hello
[11:00] <tfr42> we are still waiting ...
[11:01] <elbarado> Good morning / Guten Morgen!
[11:01] <dstenger> Hello
[11:03] <copierrj> hi
[11:03] <dstenger> Hi
[11:03] <elbarado> hi!
[11:03] <tfr42> Hi
[11:03] <tfr42> let's start
[11:03] <tfr42> I just received a message from Stephan that he could not join
[11:04] <tfr42> I am opening the voice channel
[11:04] <tfr42> https://hangouts.google.com/call/3MC6Z23gvFKxMsAwKxDNAAEI
[11:05] <tfr42> What's on the agenda for today?
[11:06] <tfr42> log from last TMC meeting is here https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20180824
[11:06] <tfr42> still unresolved is the issue with travis-ci failing
[11:06] <tfr42> let's keep it on the agenda
[11:09] <tfr42> as long as travis is failing we are blocked to proceed with merging pull request
[11:09] <tfr42> other topics are just for information
[11:09] <tfr42> OSGeoLive 12.0 is out
[11:10] <tfr42> INSPIRE Conference in Antwert in 2 weeks
[11:10] <tfr42> deegree project status report for OSGeo AGM 2018
[11:12] <tfr42> ok starting from the bottom
[11:12] <tfr42> The slide for AGM is there
[11:12] <tfr42> any feedback?
[11:12] <copierrj> looks great
[11:12] <tfr42> +1
[11:13] <tfr42> INSPIRE conf in Antwerp 18-21 Sept. 2018
[11:13] <tfr42> we are present as OSGeo Europe with other organisations
[11:13] <tfr42> please join
[11:16] <tfr42> OSGeoLive 12.0 is now final and deegree 3.4.1 is included see https://twitter.com/deegree_org/status/1037984684159000576
[11:18] <tfr42> then let's move on the most important topic: tavis-ci failing
[11:18] <tfr42> any findings we can share?
[11:19] <tfr42> is there anything besides https://github.com/deegree/deegree3/issues/852 which can explain the issue
[11:27] <tfr42> and we still haven't solved issue https://github.com/deegree/deegree3/issues/651
[11:28] <tfr42> @copierrj: can you add your suggestions to #651?
[11:30] <tfr42> we need definitly an improved integration test setup
[11:32] <tfr42> thanks
[11:32] <tfr42> I observed the build failed on travis when building the deegree-tools-config missing deegree-sqldialect-oracle dependency, see log of https://travis-ci.org/deegree/deegree3/jobs/425639077
[11:35] <tfr42> This requires to activate the oracle maven profile and to pass the credentials to access the private nexus artifact repository
[11:35] <tfr42> any ideas for this?
[11:36] <copierrj> https://docs.travis-ci.com/user/environment-variables/#defining-encrypted-variables-in-travisyml
[11:38] <tfr42> in combination with maven -encrypt-password this could work
[11:40] <tfr42> New issue https://github.com/deegree/deegree3/issues/922
[11:41] <tfr42> documented the issue
[11:42] <tfr42> added the steps which should solve the problem
[11:42] <tfr42> to issue #922
[11:42] <tfr42> anything else
[11:45] <tfr42> shall we have a look on https://github.com/deegree/deegree-maven-plugin/pull/9 since we are blocked on the deegree project?
[11:46] <copierrj> https://github.com/deegree/deegree3/pull/916
[11:53] <tfr42> what about merge PR #9
[11:53] <tfr42> then update PR#914 to deegree-maven-plugin version 2.0.1
[11:53] <tfr42> and give it a try?
[11:53] <copierrj> ok
[11:53] <copierrj> won't hurt
[11:53] <dstenger> +1
[11:53] <tfr42> +1
[11:53] <tfr42> @ndrs: Anything you suggest?
[11:54] <@ndrs> sounds like a plan
[11:54] <copierrj> merged #9
[11:54] <tfr42> super
[11:54] <tfr42> I will start the relase build
[11:55] <tfr42> build is running
[11:55] <tfr42> @ndrs: Any ideas for the issue with the failing travis-ci build?
[11:56] <@ndrs> the new version of the maven plugin should fix a couple of issues
[11:56] <@ndrs> I'm unsure if there are travis specific problems left (those were issues that I also experienced locally)
[11:58] <tfr42> snapshot build for the maven plugin was OK
[11:58] <tfr42> release build started
[11:58] <tfr42> http://buildserver.deegree.org/view/misc/job/deegree-maven-plugin/2288/
[11:59] <tfr42> regarding JAI I have opened an new issue https://github.com/deegree/deegree3/issues/919
[12:00] <tfr42> any ideas how to get rid of Oracle's JAI?
[12:00] <tfr42> so, back to the maven plugin
[12:00] <tfr42> release is donw
[12:01] <@ndrs> great, I can bump the version in 916 in the next few days I hope
[12:03] <tfr42> I just did it
[12:03] <tfr42> https://github.com/deegree/deegree3/pull/914
[12:03] <tfr42> has been updated
[12:03] <tfr42> let's wait for travis
[12:04] <tfr42> sorry, it was https://github.com/deegree/deegree3/pull/914
[12:04] <tfr42> travis is running
[12:05] <tfr42> so, let's wait for travis
[12:05] <@ndrs> I'll have to leave in a couple of minutes, is there anything else you need to know?
[12:05] <tfr42> ok
[12:06] <tfr42> For today we are done.
[12:06] <tfr42> I will prepare a pull request for the local settings.xml to resolve the issue with the oracle dependencies
[12:06] <tfr42> final topic
[12:06] <tfr42> next TMC meeting?
[12:07] <tfr42> in three weeks? in two weeks i will be in antwerp at the INSPIRE conference
[12:08] <tfr42> 2019-09-28, 11-12 ?
[12:08] <tfr42> +1
[12:08] <dstenger> 0
[12:08] <dstenger> +1 (but not available)
[12:08] <copierrj> +1
[12:08] <tfr42> thanks
[12:09] <tfr42> than we meet in three weeks and do have some issues to resolve until then.
[12:09] <tfr42> good luck!
[12:10] <copierrj> bye
[12:10] <tfr42> bye
```