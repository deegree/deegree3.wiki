# TMC Meeting Minutes 2018-07-06

(10:59) - Sie sind nun in #deegree  
(10:59) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(10:59) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(11:03) &lt;tfr42&gt;Hello  
(11:03) &lt;copierrj&gt;hi  
(11:03) &lt;StephanR&gt;Hi  
(11:04) &lt;tfr42&gt;Our voice channel  
(11:04) &lt;tfr42&gt;https://hangouts.google.com/call/bepeBB4wSn1Fb-YzvKKQAAEI  
(11:06) &lt;tfr42&gt;After last TMC meeting we have published deegree 3.4.1  
(11:07) &lt;tfr42&gt;for today we have some PR for 3.4.2  
(11:07) &lt;tfr42&gt;https://github.com/deegree/deegree3/pulls?utf8=✓&q=is%3Apr+is%3Aopen+milestone%3A3.4.2  
(11:08) &lt;tfr42&gt;and for the 3.3.x line we still have PR open  
(11:08) &lt;tfr42&gt;https://github.com/deegree/deegree3/pulls?utf8=✓&q=is%3Apr+is%3Aopen+milestone%3A3.3.22  
(11:11) &lt;tfr42&gt;The PR are not addressing any critical bug or security issue  
(11:11) &lt;tfr42&gt;so I do propose to close them with a short statement  
(11:13) &lt;copierrj&gt;This pull request seems stuck for quite a long time. Therefore the TMC decided to close this pull request.  Also note: the 3.3 branch is no longer supported and no subsequent releases are to be expected.  
(11:13) &lt;tfr42&gt;+1  
(11:13) &lt;StephanR&gt;+1  
(11:15) &lt;copierrj&gt;all PRs for 3.3 branch are closed  
(11:15) &lt;tfr42&gt;Ok, let's move on with 3.4.x line  
(11:16) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/718  
(11:17) - dstenger joined  
(11:17) &lt;copierrj&gt;+1  
(11:17) &lt;tfr42&gt;+1  
(11:17) &lt;StephanR&gt;+1  
(11:18) &lt;copierrj&gt;merged  
(11:18) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/776  
(11:20) &lt;tfr42&gt;+1  
(11:20) &lt;copierrj&gt;+1  
(11:20) &lt;StephanR&gt;+1  
(11:20) &lt;copierrj&gt;merged  
(11:21) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/790  
(11:21) &lt;copierrj&gt;+1  
(11:21) &lt;StephanR&gt;+1  
(11:22) &lt;tfr42&gt;+1  
(11:22) &lt;copierrj&gt;merged  
(11:22) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/802  
(11:24) &lt;copierrj&gt;+1  
(11:24) &lt;tfr42&gt;+1  
(11:24) &lt;StephanR&gt;+1  
(11:24) &lt;copierrj&gt;merged  
(11:25) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/806  
(11:26) &lt;tfr42&gt;skip for now  
(11:26) &lt;tfr42&gt;-1  
(11:26) &lt;StephanR&gt;-1  
(11:26) &lt;copierrj&gt;post a comment?  
(11:27) &lt;tfr42&gt;@jarped Could you please verify if the PR #812 does fix your issue? And this PR need to be rebased to current master.  
(11:28) &lt;StephanR&gt;In PR #812 the Lexer is enhanced to '\u0080'..'\ufffe'  
(11:29) &lt;StephanR&gt;In PR #806 the Lexer wants to be extended to '\u00C0'..'\u00D6'|'\u00D8'..'\u00F6'|'\u00F8'..'\u00FF' which for me is already included in #812  
(11:29) &lt;tfr42&gt;@jarped Could you please verify if the PR #812 does fixes your issue?  
(11:30) &lt;copierrj&gt;closed  
(11:30) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/809  
(11:35) &lt;copierrj&gt;skipping issue for now  
(11:35) &lt;tfr42&gt;skip for now - it is changing the public API  
(11:35) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/810  
(11:36) &lt;copierrj&gt;needs rebase  
(11:36) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/816  
(11:39) &lt;dstenger&gt;https://github.com/deegree/deegree3/wiki/Axis-order-handling  
(11:39) &lt;dstenger&gt;&lt;crs:Id&gt;epsg:4269&lt;/crs:Id&gt;  
(11:43) &lt;tfr42&gt;The deegree way of dealing with axis-awareness is to split the CRS definition into a not axis-aware part (backward compatible) using short ID and a axis-aware definition with the urn-id.  
(11:44) &lt;StephanR&gt;For example see epsg:31468 and http://www.opengis.net/gml/srs/epsg.xml#31468 where the crs definition is split.  
(11:44) &lt;tfr42&gt;I do propose to skip for now  
(11:44) &lt;tfr42&gt;and ask for rework  
(11:45) &lt;tfr42&gt;-1  
(11:45) &lt;copierrj&gt;-1  
(11:45) &lt;StephanR&gt;-1 skip for now  
(11:45) &lt;copierrj&gt;skipping  
(11:45) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/829  
(11:48) &lt;StephanR&gt;+1  
(11:49) &lt;copierrj&gt;+1  
(11:49) &lt;tfr42&gt;+1  
(11:49) &lt;dstenger&gt;+1  
(11:50) &lt;copierrj&gt;merged  
(11:50) &lt;copierrj&gt;and issue closed  
(11:50) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/835  
(11:52) &lt;copierrj&gt;+1  
(11:52) &lt;tfr42&gt;+1  
(11:52) &lt;dstenger&gt;+1  
(11:53) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/835/files#diff-d37b462d3604fceecdc94c9cf14b40f0R47  
(11:53) &lt;StephanR&gt;Was it intended to use the generic Enum Type there ?  
(12:00) &lt;tfr42&gt;please open an issue for this  
(12:00) &lt;StephanR&gt;+1  
(12:00) &lt;tfr42&gt;we try to deliver an explaination  
(12:00) &lt;tfr42&gt;+1  
(12:00) &lt;copierrj&gt;merged  
(12:01) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/872  
(12:02) &lt;tfr42&gt;+1  
(12:03) &lt;copierrj&gt;+1  
(12:03) &lt;dstenger&gt;+1  
(12:03) &lt;StephanR&gt;+1  
(12:03) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/878  
(12:04) &lt;tfr42&gt;+1  
(12:04) &lt;copierrj&gt;+1  
(12:04) &lt;dstenger&gt;+1  
(12:05) &lt;StephanR&gt;+1  
(12:05) &lt;copierrj&gt;merged  
(12:05) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/909  
(12:07) &lt;copierrj&gt;+1 (for merge after last fix)  
(12:07) &lt;StephanR&gt;+1 (for merge after link fix)  
(12:08) &lt;tfr42&gt;+1  
(12:08) &lt;tfr42&gt;I will update from TC 8.0 to TC 8.5  
(12:08) &lt;tfr42&gt;#905 can be close then  
(12:08) &lt;tfr42&gt;do you agree?  
(12:08) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/905  
(12:08) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/905  
(12:09) &lt;copierrj&gt;+1  
(12:09) &lt;StephanR&gt;+1  
(12:10) &lt;dstenger&gt;+1  
(12:10) &lt;tfr42&gt;then we are done  
(12:10) &lt;tfr42&gt;I will prepare 3.4.2 release version  
(12:10) &lt;tfr42&gt;and anounce it to the Mailing Lists  
(12:11) &lt;tfr42&gt;next meeting?  
(12:12) &lt;copierrj&gt;20th of july?  
(12:12) &lt;tfr42&gt;Dirk will be at the FOSS4GE in Portugal  
(12:12) &lt;tfr42&gt;and talk about OSGeo deegree  
(12:12) &lt;tfr42&gt;for 20th July is ok  
(12:12) &lt;tfr42&gt;+1  
(12:12) &lt;StephanR&gt;fine for me too  
(12:12) &lt;copierrj&gt;+1  
(12:13) &lt;copierrj&gt;bye  
