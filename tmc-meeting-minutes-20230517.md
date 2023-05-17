# TMC Meeting Minutes 2023-05-11

(17:00) &lt;StephanR&gt;Hi  
(17:00) &lt;dstenger[m]&gt;Hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/bju-mwon-cdi  
(17:06) &lt;tfr&gt;🤩What do we have on our agenda for today?  
(17:07) &lt;tfr&gt;Outcome of code sprint  
(17:07) &lt;tfr&gt;Next steps for release v3.5.0  
(17:13) - copierrj joined  
(17:13) &lt;copierrj&gt;hi  
(17:13) &lt;StephanR&gt;Hi  
(17:13) &lt;StephanR&gt;https://meet.google.com/bju-mwon-cdi  
(17:13) &lt;tfr&gt;Hi  
(17:22) &lt;tfr&gt;any other topic we would like to talk today?  
(17:24) &lt;tfr&gt;Getting rid of dependencies to get deergree 3.6 ready for Java 17  
(17:24) &lt;tfr&gt;Anything else?  
(17:24) &lt;StephanR&gt;Not from me  
(17:25) &lt;tfr&gt;Ok, then everyone may read the posting to the mailing list?  
(17:25) &lt;tfr&gt;https://sourceforge.net/p/deegree/mailman/message/37845925/  
(17:26) &lt;tfr&gt;The release version 3.4.33 has been built, published to the website   
(17:27) &lt;StephanR&gt;Looks good to me  
(17:28) &lt;tfr&gt;Release v3.4.33 is available https://github.com/deegree/deegree3/releases/tag/deegree-3.4.33  
(17:35) &lt;tfr&gt;and from https://www.deegree.org/download/  
(17:37) &lt;tfr&gt;Any volunteer for testing the 3.4.33 version?  
(17:42) &lt;tfr42[m]&gt;Any volunteer for testing the 3.4.33 version?   
(17:43) &lt;julianzz[m]&gt;I would love to do that!  
(17:43) &lt;tfr&gt;Thank you!  
(17:43) &lt;copierrj&gt;great!  
(17:44) &lt;tfr&gt;Now let's do the preparation for 3.5  
(17:44) &lt;tfr&gt;https://github.com/deegree/deegree3/pull/1519  
(17:44) &lt;log-bot&gt;deegree3#1519 Fixed build step for quality checks by using the warnings ng jenkins plugin [CI and build]  
(17:44) &lt;log-bot&gt;deegree3#1519  tfr42 wants to merge 1 commits (1 files) from deegree:main-fixreleasepipeline  
(17:44) &lt;log-bot&gt;deegree3#1519  build success at 2023-05-17 11:05 see https://buildserver.deegree.org/job/pull-request/job/PR-1519/1/display/redirect  
(17:45) &lt;StephanR&gt;+1  
(17:45) &lt;dstenger[m]&gt;+1  
(17:45) &lt;julianzz[m]&gt;+1  
(17:46) &lt;copierrj&gt;+1  
(17:47) &lt;StephanR&gt;merged  
(17:49) &lt;tfr&gt;Shall we merge PR https://github.com/deegree/deegree3/pull/1515 into main now?  
(17:49) &lt;log-bot&gt;deegree3#1515 Remove SVN keywords from codebase [enhancement]  
(17:49) &lt;log-bot&gt;deegree3#1515  stephanr wants to merge 3 commits (2453 files) from gritGmbH:enhancement/remove-svn-keywords  
(17:49) &lt;log-bot&gt;deegree3#1515  build success at 2023-05-14 18:00 see https://buildserver.deegree.org/job/pull-request/job/PR-1515/1/display/redirect  
(17:51) &lt;tfr&gt;I am in favor to have this change in 3.5.0 already  
(17:51) &lt;tfr&gt;+1   
(17:51) &lt;StephanR&gt;+1  
(17:51) &lt;dstenger[m]&gt;+1  
(17:52) &lt;copierrj&gt;+1  
(17:52) &lt;copierrj&gt;merged  
(17:55) &lt;tfr&gt;https://buildserver.deegree.org/job/deegree-3.5-release-pipeline/ build job has been started  
(17:55) &lt;tfr&gt;As soon as it completes without an error  
(17:55) &lt;tfr&gt;I will re-run the pipeline with rel.version 3.5.0-RC1  
(17:57) &lt;tfr&gt;sorry, the naming convention is 3.5-RC1  
(17:57) &lt;copierrj&gt;+1  
(17:57) &lt;StephanR&gt;+1  
(17:57) &lt;dstenger[m]&gt;+1  
(17:58) &lt;tfr&gt;We need an volunteer for testing this RC version as well?!  
(18:00) &lt;julianzz[m]&gt;+1  
(18:00) &lt;julianzz[m]&gt;I can volunteer to test it  
(18:05) &lt;tfr&gt;Thanks  
(18:07) &lt;StephanR&gt;Should we delete the schemas hosted under the path https://schemas.deegree.org/3.5/ and https://schemas.deegree.org/3.5.0-SNAPSHOT/ now ?  
(18:08) &lt;dstenger[m]&gt;+1  
(18:10) &lt;StephanR&gt;+1  
(18:10) &lt;copierrj&gt;+1  
(18:12) &lt;tfr&gt;+1  
(18:12) &lt;julianzz[m]&gt;+1  
(18:12) &lt;StephanR&gt;done  
(18:13) &lt;tfr&gt;Next TMC meeting?  
(18:14) &lt;tfr&gt;Next week?  
(18:14) &lt;tfr&gt;24th of May 1700-1800?  
(18:15) &lt;dstenger[m]&gt;+1  
(18:15) &lt;copierrj&gt;+1  
(18:15) &lt;StephanR&gt;+1  
(18:15) &lt;julianzz[m]&gt;+1  
(18:18) &lt;copierrj&gt;bye  
(18:18) - copierrj quit (Quit: Client closed)  
(18:18) &lt;dstenger[m]&gt;Bye  
(18:18) &lt;StephanR&gt;bye  
