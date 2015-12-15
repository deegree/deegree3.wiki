<pre>
[10:13] <tfr42> Hi
[10:13] <copierrj> hi
[10:13] <StephanR> hi
[10:13] <tfr42> sorry for beeing late
[10:13] <tfr42> shall we open the voice channel on skype?
[10:13] <copierrj> sure
[10:13] <copierrj> you'll call us?
[10:13] <tfr42> yep
[10:13] <tfr42> I don't see you online
[10:15] <tfr42> Are you connecting?
[10:16] <copierrj> how about now?
[10:16] <tfr42> Better
[10:17] <tfr42> We are complete
[10:17] <copierrj> let's start
[10:18] <tfr42> Let's start with the PR for 3.3 line
[10:18] <copierrj> we've one pull request for 3.3
[10:18] <tfr42> https://github.com/deegree/deegree3/pull/582
[10:21] <tfr42> as a test environment the following docker image can be used https://hub.docker.com/r/vicusik/dev-postgis1.5/
[10:21] <tfr42> https://github.com/padawannn/Docker-PostgreSQL-9.1.2-PostGIS-1.5.8
[10:23] <tfr42> The PR for 3.4 is https://github.com/deegree/deegree3/pull/583
[10:24] <copierrj> i'll create a fix soon
[10:24] <tfr42> great, thanks!
[10:24] <tfr42> Let's 3.4 PR
[10:24] <tfr42> continue
[10:25] <tfr42> https://github.com/deegree/deegree3/pull/494
[10:25] <tfr42> any updates?
[10:29] <tfr42> still issue unresolved that shape and oracle/postgis geometry have different orientation
[10:45] <tfr42> we will keep this for the 3.4 line
[10:46] <tfr42> an update of the PR shall go into the next RC release
[10:49] <copierrj> new issue regarding geometry orientation: https://github.com/deegree/deegree3/issues/645
[10:49] <tfr42> OK
[10:49] <tfr42> then
[10:49] <tfr42> https://github.com/deegree/deegree3/pull/496
[10:55] <StephanR> http://www.ibm.com/developerworks/library/x-extenum/
[10:59] <tfr42> Will be moved to 3.5
[11:00] <tfr42> https://github.com/deegree/deegree3/pull/576
[11:00] <tfr42> We need feedback, so move it to 3.5
[11:01] <tfr42> https://github.com/deegree/deegree3/pull/583
[11:01] <tfr42> we talked about it
[11:01] <tfr42> next is https://github.com/deegree/deegree3/pull/619
[11:09] <tfr42> we will keep it for 3.4
[11:09] <tfr42> ready to merge?
[11:09] <tfr42> your votes please
[11:10] <StephanR> +1
[11:10] <tfr42> +1
[11:11] <copierrj> +1
[11:12] <tfr42> https://github.com/deegree/deegree3/pull/622
[11:18] <copierrj> new issue: https://github.com/deegree/deegree3/issues/649
[11:19] <StephanR> I think the current handling was intended to use local files see: https://github.com/deegree/deegree3/blob/master/pom.xml#L86
[11:19] <copierrj> could you add this to the new issue?
[11:19] <tfr42> tests are failing due to outdated XSD files on schemas.deegree.org
[11:19] <StephanR> k, i write a comment on this
[11:21] <tfr42> +1
[11:21] <copierrj> +1
[11:31] <copierrj> revised opinion: -1
[11:31] <StephanR> -1 (as the schema version should be updated to 3.4)
[11:33] <tfr42> https://github.com/deegree/deegree3/issues/650
[11:34] <tfr42> we skip this
[11:34] <tfr42> and continue with https://github.com/deegree/deegree3/pull/631
[11:35] <copierrj> +1
[11:35] <tfr42> +1
[11:35] <StephanR> +1
[11:35] <copierrj> merged
[11:35] <tfr42> https://github.com/deegree/deegree3/pull/632
[11:38] <tfr42> we keep it for 3.4
[11:38] <tfr42> but needs update
[11:38] <tfr42> due to broken maven dependencies
[11:38] <tfr42> https://github.com/deegree/deegree3/pull/637
[11:39] <tfr42> +1
[11:39] <copierrj> +1
[11:39] <StephanR> +1
[11:39] <copierrj> merged
[11:40] <tfr42> https://github.com/deegree/deegree3/pull/638
[11:40] <copierrj> +1
[11:42] <StephanR> +1
[11:42] <tfr42> +1
[11:42] <copierrj> merged
[11:43] <tfr42> https://github.com/deegree/deegree3/pull/639
[11:43] <tfr42> +1
[11:44] <copierrj> +1
[11:44] <StephanR> +1
[11:44] <copierrj> merged
[11:45] <tfr42> https://github.com/deegree/deegree3/pull/640
[11:45] <copierrj> +1
[11:45] <tfr42> +1
[11:45] <StephanR> +1
[11:46] <copierrj> merged
[11:46] <tfr42> https://github.com/deegree/deegree3/pull/641
[11:47] <copierrj> +1
[11:48] <tfr42> +1
[11:48] <StephanR> +1
[11:48] <copierrj> merged
[11:49] <tfr42> https://github.com/deegree/deegree3/pull/642
[11:50] <copierrj> +1
[11:50] <tfr42> +1
[11:50] <StephanR> +1
[11:50] <copierrj> merged
[11:51] <tfr42> https://github.com/deegree/deegree3/pull/646
[11:51] <copierrj> +1
[11:52] <tfr42> +1
[11:52] <StephanR> +1
[11:52] <copierrj> merged
[11:52] <tfr42> https://github.com/deegree/deegree3/pull/647
[11:54] <tfr42> it is broken
[11:54] <tfr42> update required
[11:55] <tfr42> but we will keep it for 3.4
[11:55] <tfr42> and we shall drop Java 6 support in 3.5
[11:59] <tfr42> the issue with the collection in Java SE 8 is in src/test/java/org/deegree/tile/persistence/remotewms/RemoteWMSTileStoreTest.java handled
[11:59] <copierrj> new issue: https://github.com/deegree/deegree3/issues/651
[11:59] <tfr42> but it might be that other parts of the code are affected too
[12:04] <tfr42> remove support for java 6 is in https://github.com/deegree/deegree3/issues/652
[12:12] <tfr42> We will add a comment to all PR labled "STUCK" that is the last chance to update those
[12:12] <tfr42> otherwise we will close them
[12:12] <tfr42> OK?
[12:13] <copierrj> fine with me
[12:13] <StephanR> ok fine
[12:16] <tfr42> next TMC meeting Tuesday 22nd Dec at 15:00
[12:16] <copierrj> ok
[12:16] <StephanR> that would fine
[12:16] <copierrj> target for that meeting: RC
[12:17] <tfr42> I will run the maven release for 3.4 today
</pre>