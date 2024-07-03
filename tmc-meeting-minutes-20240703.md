# Meeting Minutes 2024-07-03

(17:14) &lt;StephanR&gt;Hi  
(17:14) &lt;copierrj&gt;hi  
(17:14) &lt;StephanR&gt;Is there alread a meet channel ?  
(17:14) &lt;copierrj&gt;no, not yet  
(17:14) &lt;StephanR&gt;https://meet.google.com/pwt-wptf-oge  
(17:16) &lt;tfr42&gt;Chat log from last Meeting  
(17:16) &lt;tfr42&gt;https://meet.google.com/pwt-wptf-oge  
(17:16) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20240619  
(17:18) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1689  
(17:18) &lt;log-bot&gt;deegree3#1689 CLOSED Unable to insert negative coordinate values in MS SQL Server [bug]  
(17:18) &lt;log-bot&gt;deegree3#1689  datsnew opened this issue on 2024-05-30 11:52 * updated 2024-06-21 14:45 * 4 comments  
(17:24) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/98  
(17:26) &lt;copierrj&gt;+1  
(17:26) &lt;StephanR&gt;+1  
(17:26) &lt;tfr42&gt;+1  
(17:26) &lt;copierrj&gt;merged  
(17:28) &lt;tfr42&gt;Open PR   
(17:28) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1719  
(17:28) &lt;log-bot&gt;deegree3#1719 Fixed typo in maven property axiom.version [CI and build]  
(17:28) &lt;log-bot&gt;deegree3#1719  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/typoAxiomProp-3.6  
(17:28) &lt;log-bot&gt;deegree3#1719  build success at 2024-06-19 17:12 see https://buildserver.deegree.org/job/pull-request/job/PR-1719/2/display/redirect  
(17:30) &lt;StephanR&gt;failing pulling git@github.com:deegree/infrastructure-demo.git  
(17:31) &lt;copierrj&gt;_1  
(17:32) &lt;copierrj&gt;+1  
(17:32) &lt;tfr42&gt;+1  
(17:32) &lt;StephanR&gt;+1  
(17:32) &lt;copierrj&gt;merged  
(17:36) &lt;StephanR&gt;now this url failed ... https://repo.deegree.org/service/rest/v1/search/assets/download?repository=public&maven.groupId=org.deegree&maven.artifactId=deegree-webservices&maven.extension=war&maven.baseVersion=3.5.0-SNAPSHOT&sort=version  
(17:38) &lt;tfr42&gt;shall we switch to 3.5.0 RELEASE or even to 3.5.8 bugfix version?  
(17:39) &lt;StephanR&gt;ogcri-snapshot.Dockerfile  
(17:45) &lt;tfr42&gt;PR without the SNAPSHOT suffix for the docker file will be created  
(17:45) &lt;tfr42&gt;Then 3.5.0 version will be used  
(17:45) &lt;tfr42&gt;Next PR  
(17:45) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1717  
(17:45) &lt;log-bot&gt;deegree3#1717 Upgraded maven plugins to latest version [enhancement,CI and build]  
(17:45) &lt;log-bot&gt;deegree3#1717  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/pluginsUpgrade-3.6  
(17:45) &lt;log-bot&gt;deegree3#1717  build success at 2024-06-19 17:23 see https://buildserver.deegree.org/job/pull-request/job/PR-1717/2/display/redirect  
(17:47) &lt;copierrj&gt;+1  
(17:47) &lt;StephanR&gt;+1  
(17:47) &lt;tfr42&gt;+1  
(17:48) &lt;copierrj&gt;merged  
(17:49) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/99  
(17:51) &lt;copierrj&gt;let's discuss this change next meeting?  
(17:51) &lt;tfr42&gt;+1  
(17:51) &lt;StephanR&gt;+1  
(17:52) &lt;copierrj&gt;+1  
(17:53) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1715  
(17:53) &lt;log-bot&gt;deegree3#1715 Remove links to HTTP and replace them with HTTPS [enhancement,easy]  
(17:53) &lt;log-bot&gt;deegree3#1715  julianzz98 wants to merge 1 commits (2 files) from lat-lon:fix/changehttptohttps-1714  
(17:53) &lt;log-bot&gt;deegree3#1715  build success at 2024-06-19 17:24 see https://buildserver.deegree.org/job/pull-request/job/PR-1715/3/display/redirect  
(17:53) &lt;copierrj&gt;+1  
(17:53) &lt;tfr42&gt;+1  
(17:53) &lt;StephanR&gt;+1  
(17:54) &lt;copierrj&gt;merged  
(17:56) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1712  
(17:56) &lt;log-bot&gt;deegree3#1712 Adjust the information displayed in the service metadata example of deegree [enhancement,ready,easy]  
(17:56) &lt;log-bot&gt;deegree3#1712  julianzz98 wants to merge 2 commits (1 files) from julianzz98:fix/adjustservicemetadataexample-1551  
(17:56) &lt;log-bot&gt;deegree3#1712  build success at 2024-06-19 17:35 see https://buildserver.deegree.org/job/pull-request/job/PR-1712/4/display/redirect  
(17:58) &lt;tfr42&gt;+0  
(17:58) &lt;StephanR&gt;+0  
(17:58) &lt;copierrj&gt;+-0  
(18:00) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1722  
(18:00) &lt;log-bot&gt;deegree3#1722 Write schemaLocation with https in WMS 1.1.3 capabilities (3.6) [WMS]  
(18:00) &lt;log-bot&gt;deegree3#1722  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/httpsWmsCapabilities-264-main  
(18:00) &lt;log-bot&gt;deegree3#1722  build success at 2024-06-24 07:02 see https://buildserver.deegree.org/job/pull-request/job/PR-1722/1/display/redirect  
(18:00) &lt;StephanR&gt;As it is alread used al over the place see https://github.com/search?q=repo%3Adeegree%2Fdeegree3%20Gerhard%20Mercator&type=code  
(18:00) &lt;StephanR&gt;so regarding #1712 -&gt; +1  
(18:00) &lt;copierrj&gt;merged 1712  
(18:02) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1721  
(18:02) &lt;log-bot&gt;deegree3#1721 Write schemaLocation with https in WMS 1.1.3 capabilities (3.5) [WMS]  
(18:02) &lt;log-bot&gt;deegree3#1721  lgoltz wants to merge 1 commits (1 files) from lat-lon:feature/httpsWmsCapabilities-264  
(18:02) &lt;log-bot&gt;deegree3#1721  build success at 2024-06-24 07:02 see https://buildserver.deegree.org/job/pull-request/job/PR-1721/1/display/redirect  
(18:02) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1721  
(18:02) &lt;copierrj&gt;+1  
(18:02) &lt;StephanR&gt;+1 (#1721/#1722)  
(18:02) &lt;tfr42&gt;+1 (for both PR)  
(18:02) &lt;copierrj&gt;both merged  
(18:03) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1720  
(18:03) &lt;log-bot&gt;deegree3#1720 Upgraded dependencies to fit with Spring Boot 3.3.0  [dependencies]  
(18:03) &lt;log-bot&gt;deegree3#1720  tfr42 wants to merge 4 commits (1 files) from lat-lon:fix/dependencies-3.6  
(18:03) &lt;log-bot&gt;deegree3#1720  build success at 2024-07-01 07:00 see https://buildserver.deegree.org/job/pull-request/job/PR-1720/4/display/redirect  
(18:07) &lt;StephanR&gt;see https://github.com/deegree/deegree3/blob/main/pom.xml#L1206-L1212  
(18:07) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1718  
(18:07) &lt;log-bot&gt;deegree3#1718 Clearify the use of Spring BOM in deegree root POM dependencyManagement section [TMC discussion]  
(18:07) &lt;log-bot&gt;deegree3#1718  tfr42 opened this issue on 2024-06-18 15:16 * updated 2024-06-20 08:08 * 1 comments  
(18:10) - bakerst: [Global Notice] Attention ZNC users: An RCE vulnerability has been discovered in ZNC's modtcl. You should disable this module until patched (https://libera.chat/news/zncpsa) (CVE-2024-39844)  
(18:19) &lt;tfr42&gt;Please vote for https://github.com/deegree/deegree3/pull/1720  
(18:19) &lt;log-bot&gt;deegree3#1720 Upgraded dependencies to fit with Spring Boot 3.3.0  [dependencies]  
(18:19) &lt;log-bot&gt;deegree3#1720  tfr42 wants to merge 4 commits (1 files) from lat-lon:fix/dependencies-3.6  
(18:19) &lt;log-bot&gt;deegree3#1720  build success at 2024-07-01 07:00 see https://buildserver.deegree.org/job/pull-request/job/PR-1720/4/display/redirect  
(18:19) &lt;tfr42&gt;+1  
(18:19) &lt;copierrj&gt;+1  
(18:19) &lt;StephanR&gt;+1  
(18:20) &lt;copierrj&gt;merged  
(18:20) &lt;tfr42&gt;Next Meeting?  
(18:20) &lt;tfr42&gt;in 2 weeks  
(18:21) &lt;copierrj&gt;17th of July  
(18:21) &lt;tfr42&gt;+1  
(18:21) &lt;copierrj&gt;17:00h-18:00h  
(18:21) &lt;StephanR&gt;+1  
(18:21) &lt;copierrj&gt;+1  
(18:21) &lt;tfr42&gt;+1  
(18:21) &lt;tfr42&gt;Ok, Thanks   
