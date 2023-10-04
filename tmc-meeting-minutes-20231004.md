# Meeting Minutes 2023-10-04

(16:58) &lt;julianzz98&gt;Hello  
(16:59) &lt;StephanR&gt;Hi  
(16:59) - copierrj joined  
(16:59) &lt;stenger&gt;Hi  
(16:59) &lt;copierrj&gt;hi  
(16:59) &lt;StephanR&gt;Hi  
(16:59) &lt;StephanR&gt;https://meet.google.com/zyo-dsad-pzf  
(17:01) &lt;copierrj&gt;agenda:  
(17:02) &lt;copierrj&gt;left over from last meeting: https://github.com/deegree/deegree3/pull/1575  
(17:02) &lt;log-bot&gt;deegree3#1575 Bump org.apache.xmlgraphics:batik-* from 1.14 to 1.17  
(17:02) &lt;log-bot&gt;deegree3#1575  copierrj wants to merge 6 commits (1 files) from deegree:batik  
(17:02) &lt;log-bot&gt;deegree3#1575  build error at 2023-09-20 17:21 see https://buildserver.deegree.org/job/pull-request/job/PR-1575/1/display/redirect  
(17:03) &lt;stenger&gt;deegree Code Sprint  
(17:03) &lt;stenger&gt;Pull Requests  
(17:03) &lt;copierrj&gt;reminder to vote:  https://nuudel.digitalcourage.de/qNqJQW6eTFMTzohK  
(17:11) &lt;copierrj&gt;website dependency update  
(17:12) &lt;StephanR&gt;Side note regarding the website and the messages for the old jquery version used in the website: there was a patch in https://github.com/Phlow/feeling-responsive/pull/201  
(17:12) &lt;log-bot&gt;feeling-responsive#201 CLOSED NOT-MERGEABLE patch jquery@2.1.1 vulnerabilities  
(17:12) &lt;log-bot&gt;feeling-responsive#201  bolaurent wants to merge 1 commits (1 files) from bolaurent:patch-jquery@2.1.1-vulnerabilities  
(17:12) &lt;StephanR&gt;This patch only includes some fixes and from my understanding this probably wont stop dependabot from finding this dependency  
(17:15) &lt;copierrj&gt;for consideration: perhaps we could migrate to a simpler template  
(17:15) &lt;StephanR&gt;If i can spare a little time i will have a look on other simpler (in dependencies) jekyll theme  
(17:16) &lt;StephanR&gt;https://buildserver.deegree.org/blue/organizations/jenkins/pull-request/detail/PR-1575/1/pipeline/  
(17:18) &lt;StephanR&gt;restarted the build, maybe it was a parallel building issue  
(17:24) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1562  
(17:24) &lt;log-bot&gt;deegree3#1562 DRAFT workaround for transformation from epsg:3857 with wrong results   
(17:24) &lt;log-bot&gt;deegree3#1562  stempler wants to merge 2 commits (31 files) from stempler:gauss-test  
(17:24) &lt;log-bot&gt;deegree3#1562  build success at 2023-09-20 17:56 see https://buildserver.deegree.org/job/pull-request/job/PR-1562/5/display/redirect  
(17:25) &lt;StephanR&gt;New issue regarding Fail-at-End see https://github.com/deegree/deegree3/issues/1580  
(17:25) &lt;log-bot&gt;deegree3#1580 Optimize current Build workflow to fail ta end [CI and build]  
(17:25) &lt;log-bot&gt;deegree3#1580  stephanr opened this issue on 2023-10-04 15:25 * updated 2023-10-04 15:25 * 0 comments  
(17:26) - stenger quit (Quit: Client closed)  
(17:27) - stenger joined  
(17:39) - copierrj quit (Quit: Client closed)  
(17:41) - copierrj joined  
(17:43) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1575  
(17:43) &lt;log-bot&gt;deegree3#1575 Bump org.apache.xmlgraphics:batik-* from 1.14 to 1.17  
(17:43) &lt;log-bot&gt;deegree3#1575  copierrj wants to merge 6 commits (1 files) from deegree:batik  
(17:43) &lt;log-bot&gt;deegree3#1575  build success at 2023-10-04 15:30 see https://buildserver.deegree.org/job/pull-request/job/PR-1575/2/display/redirect  
(17:45) &lt;copierrj&gt;+1  
(17:45) &lt;StephanR&gt;+1  
(17:45) &lt;stenger&gt;+1  
(17:45) &lt;julianzz98&gt;+1  
(17:46) &lt;StephanR&gt;merged  
(17:46) &lt;julianzz98&gt;https://github.com/deegree/deegree3/pull/1579  
(17:46) &lt;log-bot&gt;deegree3#1579 Add new remote WMTS example resource [console]  
(17:46) &lt;log-bot&gt;deegree3#1579  julianzz98 wants to merge 1 commits (1 files) from lat-lon:addNewRemoteWMTSExample-1492  
(17:46) &lt;log-bot&gt;deegree3#1579  build success at 2023-09-28 15:29 see https://buildserver.deegree.org/job/pull-request/job/PR-1579/1/display/redirect  
(17:47) &lt;copierrj&gt;+1  
(17:47) &lt;stenger&gt;+1  
(17:47) &lt;StephanR&gt;+1  
(17:48) &lt;copierrj&gt;merged  
(17:52) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1540  
(17:52) &lt;log-bot&gt;deegree3#1540 Bump h2 from 2.1.210 to 2.2.220 [dependencies]  
(17:52) &lt;log-bot&gt;deegree3#1540  dependabot[bot] wants to merge 1 commits (1 files) from deegree:dependabot/maven/com.h2database-h2-2.2.220  
(17:52) &lt;log-bot&gt;deegree3#1540  build failure at 2023-09-20 18:18 see https://buildserver.deegree.org/job/pull-request/job/PR-1540/14/display/redirect  
(17:59) &lt;StephanR&gt;The test maybe also related to parallel execution  
(17:59) &lt;StephanR&gt;see https://github.com/deegree/deegree3/blob/main/deegree-tests/deegree-resource-deps-tests/src/test/resources/workspace/jdbc/simplesqlh2.xml  
(18:01) &lt;copierrj&gt;next meeting: 18th?  
(18:02) &lt;julianzz98&gt;+1  
(18:02) &lt;StephanR&gt;+1  
(18:02) &lt;copierrj&gt;18th of October 17:00h-18:00h CET  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;stenger&gt;+1  
(18:02) - copierrj quit (Quit: Client closed)  
(18:03) &lt;julianzz98&gt;+1  
(18:03) &lt;julianzz98&gt;okay  
(18:03) - copierrj joined  
(18:04) &lt;copierrj&gt;bye  
(18:04) &lt;StephanR&gt;bye  
(18:04) &lt;stenger&gt;Bye  
