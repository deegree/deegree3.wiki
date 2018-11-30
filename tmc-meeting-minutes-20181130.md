TMC meeting chat log:

```
[11:01] <dstenger> Hello all
[11:01] <tfr42> Hi
[11:01] <copierrj> hi
[11:01] <tfr42> Todays voice chat: https://hangouts.google.com/call/Rj805tmy4tF63rQGxvIgAEEI
[11:03] <tfr42> Are we complete?
[11:03] <tfr42> What is on our agenda for today?
[11:04] <tfr42> Still travisci is not able to build the full project
[11:07] <copierrj> https://github.com/deegree/deegree3/pull/914
[11:08] <copierrj> https://api.travis-ci.org/v3/job/452803855/log.txt
[11:11] <tfr42> 10:45:56] ERROR: [DefaultWorkspace] Unable to build resource RemoteOWSProvider:deegree-cite: Unable to build remote WMS: Error performing GET request on 'http://cite.lat-lon.de/deegree-compliance-tests-3.1.2/services/wms?request=GetCapabilities&service=WMS&version=1.1.1': cite.lat-lon.de: Name or service not known
[11:11] <tfr42> is fixed by https://github.com/deegree/deegree3/pull/936
[11:13] <tfr42> the output of maven was reduced by https://github.com/deegree/deegree3/pull/937
[11:17] <copierrj> +1 (for both PRs)
[11:17] <tfr42> Ok, then let's give it a try
[11:17] <tfr42> +1
[11:17] <dstenger> +1
[11:18] <copierrj> merged
[11:20] <copierrj> rebased: https://github.com/deegree/deegree3/pull/914
[11:22] <tfr42> While we are wainting something about the updates on jenkins
[11:22] <tfr42> http://buildserver.deegree.org
[11:25] <dstenger> https://hub.docker.com/u/ogccite/
[11:37] <tfr42> Cleaning up the backlog of open PR:
[11:37] <tfr42> https://github.com/deegree/deegree3/pull/323
[11:40] <tfr42> https://github.com/deegree/deegree3/pull/333
[11:44] <tfr42> https://github.com/deegree/deegree3/pull/442
[11:49] <tfr42> https://github.com/deegree/deegree3/pull/443
[11:50] <tfr42> https://github.com/deegree/deegree3/pull/496
[11:55] <tfr42> https://github.com/deegree/deegree3/pull/661
[11:58] <tfr42> https://github.com/deegree/deegree3/pull/665
[12:00] <tfr42> For next TMC meeting I will setup a doodle
[12:00] <tfr42> 7th, 14th or 21st of Dec
[12:01] <copierrj> remark: https://github.com/deegree/deegree3/pull/725
[12:07] <tfr42> OK, thanks
[12:07] <copierrj> great
[12:07] <copierrj> bye
[12:07] <dstenger> thanks
[12:07] <dstenger> bye
```