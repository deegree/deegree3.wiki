<pre>
[15:26] <StephanR> Hello everybody
[15:26] <copierrj> hi
[15:27] <tfr42> OK, let's start with the open PR
[15:30] <copierrj> ok
[15:30] <StephanR> k
[15:30] <tfr42> Anything for 3.3.18?
[15:31] <tfr42> https://github.com/deegree/deegree3/pull/582
[15:31] <tfr42> How to continue?
[15:32] <copierrj> best solution: use a conditional expression to differenciate between postgis 1.5 and 2.0
[15:33] <tfr42> in the Postgres dialect
[15:34] <copierrj> deegree.org is down
[15:34] <copierrj> www.deegree.org works
[15:34] <tfr42> http://www.deegree.org
[15:34] <tfr42> is ok
[15:37] <tfr42> not ready for inclusion
[15:37] <tfr42> So let's we proceed with the 3.4
[15:39] <copierrj> https://github.com/deegree/deegree3/issues/636
[15:39] <copierrj> new issue
[15:40] <tfr42> ok that's the issue related to the deegree.org domain DNS entry
[15:40] <tfr42> good
[15:40] <copierrj> lets start doing the pull requests
[15:40] <tfr42> https://github.com/deegree/deegree3/pull/619
[15:50] <stenger> Do you mean the FilterEncoder and KvpEncoder?
[15:51] <stenger> They are used to encode the incoming request to a map. The filter encoder is need to encode any incoming filter.
[15:53] <stenger> Those maps are used to build a new request which browse to the next page.
[15:53] <tfr42> Questions posted
[15:53] <tfr42> let's move on to the next one
[15:53] <copierrj> ok lets continue
[15:54] <tfr42> https://github.com/deegree/deegree3/pull/622
[15:55] <tfr42> travis failed to build
[15:59] <tfr42> let's skip it for now
[16:00] <tfr42> https://github.com/deegree/deegree3/pull/630
[16:01] <tfr42> +1
[16:01] <copierrj> +1
[16:01] <StephanR> +1
[16:02] <StephanR> merged
[16:02] <tfr42> https://github.com/deegree/deegree3/pull/631
[16:11] <tfr42> comment added
[16:11] <StephanR> i commented, to test this against a secondary setup
[16:11] <tfr42> not ready for inclusion now
[16:11] <tfr42> skipped
[16:11] <tfr42> https://github.com/deegree/deegree3/pull/632
[16:15] <tfr42> travis failed
[16:15] <tfr42> needs update
[16:16] <tfr42> due to missing dependency to itext library
[16:16] <tfr42> skip
[16:18] <tfr42> https://github.com/deegree/deegree3/pull/635
[16:18] <tfr42> +1
[16:19] <stenger> +1
[16:21] <copierrj> +1
[16:21] <StephanR> +1
[16:22] <tfr42> merged
[16:22] <StephanR> merged
[16:23] <tfr42> Shall we create a new pre release?
[16:24] <copierrj> +1
[16:24] <tfr42> +1
[16:24] <StephanR> +1
[16:27] <tfr42> we keep the plan to prepare the release candidate the next TMC meeting
[16:27] <copierrj> cool
[16:27] <tfr42> until then PR can be brought in
[16:27] <tfr42> it is then the last chance to add something to 3.4
[16:29] <tfr42> One final question
[16:29] <tfr42> how about support for docker?
[16:29] <copierrj> interesting question
[16:29] <tfr42> https://github.com/tfr42/deegree-docker
[16:30] <tfr42> shall we add this to the deegree github organization?
[16:34] <copierrj> +`
[16:34] <copierrj> +1
[16:34] <tfr42> +1
[16:35] <StephanR> +1
[16:37] <tfr42> Good
[16:37] <tfr42> Then I will prepare the release
[16:38] <copierrj> i'll send a doodle link
[16:38] <tfr42> and we talk in 2 weeks