<pre>
[10:09] <tfr42> Hello,
[10:09] <Dirk_> Hello
[10:09] <tfr42> are we ready to start?
[10:09] <Dirk_> I am ready
[10:09] <tfr42> I will open a voice channel via skype
[10:10] <tfr42> Who like to join?
[10:12] <copierrj> hi
[10:12] <tfr42> OK, for the moment no one. Please post your skype name in case you like to join
[10:13] <tfr42> Then let's start
[10:14] <tfr42> First topic is the change to the project structure and the proposed interim solution
[10:14] <tfr42> Please have a look on  https://github.com/deegree/deegree3/issues/603 for further information
[10:15] <tfr42> Similar information has been sent to the mailing list
[10:20] <tfr42> Present are 2 TMC members tfr42 and copierrj
[10:21] <tfr42> and Dirk_ how is contributor as https://github.com/deegree/deegree3/graphs
[10:21] <tfr42> and for the PSC jens___ is present
[10:22] <jens___> For the PSC I'd just like to let you know that both Herman and Klaus agreed to the proposed interim solution. I am in favour of it as well, of course.
[10:23] <tfr42> Then we consider that we are fulfilling the quorum for the TMC meeting
[10:24] <tfr42> Any objections?
[10:24] <copierrj> fine with me
[10:26] <tfr42> OK thank you
[10:26] <tfr42> Then we can continue
[10:26] <tfr42> Current status for CI and integrations test:
[10:26] <tfr42> https://github.com/deegree/deegree3/issues/564 and https://github.com/deegree/deegree3/issues/541
[10:29] <tfr42> The integration tests do work again
[10:30] <tfr42> and we have prepared the release pre-18 for 3.4
[10:30] <tfr42> with regards the general issue with the integration tests there is a new issue https://github.com/deegree/deegree3/issues/605
[10:31] <tfr42> very good, so we are technically prepared to proceed with the open PR?
[10:31] <copierrj> looks like it
[10:31] <Dirk_> Yes, we fixed the failing integrationtests.
[10:32] <Dirk_> The reason was that there is an external dependency to the deegree demo server which was broken.
[10:32] <tfr42> We have to send the notification to the mailing list and to update the deegree.org website
[10:32] <tfr42> any volunteers doing this?
[10:33] <tfr42> Or we skip pre-18 and announce pre-19 today in case every thing works well
[10:34] <copierrj> skip if we manage to get pre-19 out
[10:34] <tfr42> I agree
[10:34] <Dirk_> Ok
[10:36] <tfr42> Then we will start with the PR for 3.3.16- https://github.com/deegree/deegree3/milestones/3.3.16
[10:37] == paul999 [~root@phpbb/extensions/paul] has joined #deegree
[10:38] <tfr42> Indeed travis ci has failed for all PR
[10:38] <tfr42> we have an issue open - https://github.com/deegree/deegree3/issues/541
[10:42] <tfr42> We will start with https://github.com/deegree/deegree3/pull/591
[10:42] <tfr42> Please review and give your vote
[10:44] <copierrj> +1
[10:44] <tfr42> +1
[10:45] <Dirk_> https://github.com/deegree/deegree3/pull/592
[10:45] <Dirk_> +1
[10:45] <tfr42> is the PR for 3.4
[10:46] <tfr42> #591
[10:46] <tfr42> is merged
[10:47] <tfr42> then for 3.4 the corresponding PR - https://github.com/deegree/deegree3/pull/592
[10:47] <tfr42> your votes please
[10:47] <copierrj> also merged
[10:47] <tfr42> +1
[10:47] <copierrj> +1
[10:47] <copierrj> identical to 591
[10:47] <Dirk_> +1
[10:48] <tfr42> next is https://github.com/deegree/deegree3/pull/584
[10:50] <copierrj> +1 (3.4 CI succeeded)
[10:50] <tfr42> +1
[10:50] <copierrj> 3.4: pull 585
[10:52] <Dirk_> +1
[10:52] <copierrj> merged
[10:53] <tfr42> https://github.com/deegree/deegree3/pull/582
[10:54] == DFrigne [5152d431@gateway/web/freenode/ip.81.82.212.49] has joined #deegree
[10:55] <copierrj> question is: do we still care for PostGIS 1.5
[11:00] <tfr42> Please see my comment in https://github.com/deegree/deegree3/pull/582
[11:00] <copierrj> not an issue regarding 3.4 imho
[11:00] <tfr42> I propose to postpone it
[11:00] <copierrj>  agreed
[11:01] <Dirk_> agreed
[11:01] <tfr42> OK then we continue
[11:01] <tfr42> https://github.com/deegree/deegree3/pull/557
[11:03] <tfr42> for 3.4: #556
[11:03] <tfr42> there travis-ci looks good
[11:03] <tfr42> I propose to merge both
[11:03] <tfr42> do you agree?
[11:03] <copierrj> +1
[11:03] <copierrj> patch + test looks fine to me
[11:03] <Dirk_> +1
[11:04] <copierrj> both are merged
[11:04] <tfr42> perfect
[11:04] <tfr42> next is
[11:04] <tfr42> https://github.com/deegree/deegree3/pull/537
[11:04] <tfr42> for 3.4: #536
[11:06] <tfr42> Your comments please. Any new opinion?
[11:07] <tfr42> I propse to skip and to answer the open questions
[11:13] <Dirk_> https://github.com/lat-lon/deegree3/commit/de22eb1f83847a0d7f61bd2764886bdd12021b5f
[11:14] <copierrj> new issue: retain behavior of mentioned commit on top of this pull request
[11:15] <copierrj> until that issue is fixed we should postpone merging this pull request
[11:15] <tfr42> OK
[11:15] <Dirk_> OK
[11:16] <tfr42> Then move on
[11:16] <tfr42> next
[11:16] <tfr42> https://github.com/deegree/deegree3/pull/524
[11:19] <tfr42> for 3.4: #523
[11:19] <tfr42> Your vote or comment please
[11:21] <tfr42> The explaination looks fine to me
[11:21] <tfr42> +1 for 3.3 and 3.4
[11:22] <copierrj> +1
[11:23] <tfr42> OK these parts definitly needs refactoring
[11:23] <copierrj> i'll create an issue for refactoring
[11:23] <tfr42> good
[11:23] <Dirk_> +1
[11:23] == jarped [53115825@gateway/web/freenode/ip.83.17.88.37] has joined #deegree
[11:23] <copierrj> merged
[11:24] <tfr42> next
[11:24] <tfr42> https://github.com/deegree/deegree3/issues/463
[11:25] <tfr42> sorry that was an issue
[11:25] <tfr42> so we are done with 3.3
[11:27] <tfr42> I will prepare a clean run of the jenkins CI job right now to test the release http://buildserver.deegree.org/job/deegree-3.3-master/113/
[11:27] <copierrj> i'll also perform a local 3.3 build to be sure
[11:27] <tfr42> Inperfect
[11:27] <tfr42> Perfect, sorry
[11:28] <tfr42> Good then we can continue with the PR for 3.4 - https://github.com/deegree/deegree3/milestones/3.4
[11:28] <copierrj> ok
[11:29] <tfr42> Any proposal how to get through this very long list of open PR?
[11:29] <copierrj> order by date, start at the top...
[11:31] <tfr42> I do agree
[11:31] <Dirk_> https://github.com/deegree/deegree3/pull/604
[11:31] <tfr42> Do we have simple PR to start with?
[11:32] <copierrj> +1
[11:32] <Dirk_> +1
[11:32] <tfr42> +1
[11:32] <copierrj> merged
[11:33] <tfr42> https://github.com/deegree/deegree3/pull/602
[11:33] <Dirk_> +1
[11:34] <tfr42> +1
[11:34] <copierrj> +1
[11:34] == DFrigne [5152d431@gateway/web/freenode/ip.81.82.212.49] has quit [Ping timeout: 246 seconds]
[11:34] <copierrj> merged
[11:34] <Dirk_> https://github.com/deegree/deegree3/pull/570
[11:34] <Dirk_> +1
[11:35] <copierrj> +1
[11:35] <copierrj> merged
[11:35] <tfr42> very nice ;-)
[11:35] <tfr42> +1
[11:35] <Dirk_> https://github.com/deegree/deegree3/pull/528
[11:35] <copierrj> could someone grep for System.out ?
[11:36] <Dirk_> +1
[11:36] <copierrj> +1
[11:36] <copierrj> merged
[11:36] <tfr42> +1
[11:37] <Dirk_> https://github.com/deegree/deegree3/pull/590
[11:38] <tfr42> This has been tested by user already
[11:38] <tfr42> in a pre-snapshot version
[11:38] <tfr42> +1
[11:38] <copierrj> +1
[11:38] <tfr42> very good unit tests
[11:39] <Dirk_> +1
[11:39] <copierrj> merged
[11:39] <Dirk_> https://github.com/deegree/deegree3/pull/589
[11:41] == jarped [53115825@gateway/web/freenode/ip.83.17.88.37] has quit [Ping timeout: 246 seconds]
[11:41] == jarped [53115825@gateway/web/freenode/ip.83.17.88.37] has joined #deegree
[11:42] <copierrj> +1
[11:43] <tfr42> looks good
[11:43] <tfr42> +1
[11:43] <Dirk_> +1
[11:43] <copierrj> merged
[11:44] <Dirk_> https://github.com/deegree/deegree3/pull/544
[11:44] <copierrj> +1
[11:44] <Dirk_> +1
[11:44] <tfr42> +1
[11:45] <tfr42> and thanks for the good explaination
[11:45] <copierrj> merged
[11:45] <Dirk_> https://github.com/deegree/deegree3/pull/542/
[11:48] <copierrj> +1
[11:49] <tfr42> +1
[11:49] <Dirk_> +1
[11:49] <copierrj> merged
[11:50] <Dirk_> https://github.com/deegree/deegree3/pull/598/
[11:51] <copierrj> +1
[11:53] <tfr42> do we need to push something to schemas.deegree.org?
[11:54] <copierrj> would be nice to have imho
[11:55] <Dirk_> +1
[11:55] <tfr42> +1
[11:56] <copierrj> merged
[11:58] <tfr42> OK I added https://github.com/deegree/deegree3/issues/608 to publish the schema files
[11:58] <Dirk_> https://github.com/deegree/deegree3/pull/601/
[11:58] <tfr42> +1
[11:59] <copierrj> +1
[11:59] <Dirk_> +1
[11:59] <copierrj> merged
[11:59] <tfr42> OK have hit 12:00
[12:00] <tfr42> shall we make one final PR for 3.4?
[12:00] <Dirk_> https://github.com/deegree/deegree3/pull/594
[12:00] <copierrj> +1
[12:00] <Dirk_> +1
[12:01] <tfr42> +1
[12:01] <copierrj> merged
[12:02] <tfr42> good
[12:02] <tfr42> let's wrap up
[12:03] <copierrj> pull with TMC discussion tag: https://github.com/deegree/deegree3/pull/580
[12:09] <tfr42> That's a important one
[12:09] <tfr42> can we decide
[12:09] <tfr42> ?
[12:12] == jarped [53115825@gateway/web/freenode/ip.83.17.88.37] has quit [Ping timeout: 246 seconds]
[12:16] <tfr42> see my comment in https://github.com/deegree/deegree3/pull/572
[12:16] == jarped [53115825@gateway/web/freenode/ip.83.17.88.37] has joined #deegree
[12:22] <tfr42> let's postpone it
[12:23] <copierrj> ok
[12:23] <tfr42> and build it locally to check why travis failed
[12:23] <copierrj> see comment in conversation
[12:23] <tfr42> good
[12:23] <tfr42> then
[12:23] <tfr42> the build for 3.3 was successful
[12:23] <Dirk_> very good
[12:24] <tfr42> I will start the release for 3.3
[12:24] <tfr42> I have started the build for 3.4 http://buildserver.deegree.org/job/deegree-3.4-master/106/console
[12:26] <tfr42> Any proposal for a next meeting
[12:29] <tfr42> one of the next fridays 9th, 16th, 23rd of Oct
[12:29] <copierrj> i'll create a doodle
[12:29] <tfr42> doodle will be prepared and send to TMC mailing list
[12:30] <tfr42> great
[12:30] <tfr42> thanks a lot for your time and your contributions
[12:30] <copierrj> cu, bye
[12:30] <tfr42> bye
</pre>