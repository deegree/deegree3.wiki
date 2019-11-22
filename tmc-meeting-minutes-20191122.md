# TMC Meeting Minutes 2019-11-22

(11:04) &lt;tfr42&gt;Hi  
(11:04) &lt;tfr42&gt;Voice chat for today is https://hangouts.google.com/call/xZmPLwiJjYUPwqD8ENK7AEEI  
(11:04) - copierrj joined  
(11:04) &lt;copierrj&gt;hi  
(11:05) &lt;tfr42&gt;hi  
(11:05) &lt;tfr42&gt;please join https://hangouts.google.com/call/xZmPLwiJjYUPwqD8ENK7AEEI  
(11:06) &lt;tfr42&gt;Ok, let's start... what is on our agenda for today?  
(11:06) &lt;tfr42&gt;New CI action available by github, see https://github.com/deegree/deegree3/actions  
(11:07) &lt;tfr42&gt;Open PR of course  
(11:08) &lt;tfr42&gt;CfP FOSSGIS 2020 - https://pretalx.com/fossgis2020/talk/review/V978UASXPBZXFZJAQTK7V7CLZZCLTLSH  
(11:09) &lt;tfr42&gt;for information about OGC API - Features see https://twitter.com/torfri/status/1197491673644883970?s=20  
(11:12) &lt;tfr42&gt;and short discussion about https://github.com/deegree/deegree3/issues/1017  
(11:12) &lt;tfr42&gt;Let's start with the CI infrastructure  
(11:13) &lt;tfr42&gt;see https://github.com/deegree/deegree3/actions  
(11:13) &lt;tfr42&gt;https://github.com/deegree/deegree3/tree/master/.github/workflows  
(11:13) &lt;tfr42&gt;https://github.com/deegree/deegree3/blob/master/.github/workflows/maven.yml  
(11:14) &lt;tfr42&gt;https://github.com/deegree/deegree3/commit/348111b9eb8db68358c75335bc155231d6a3123d/checks?check_suite_id=314312446  
(11:15) &lt;tfr42&gt;Currently the build fails due to failed tests in module [INFO] deegree-wms-similarity-tests ....................... FAILURE [ 24.482 s]  
(11:20) &lt;tfr42&gt;I opened a new issue https://github.com/deegree/deegree3/issues/1018  
(11:22) &lt;tfr42&gt;I propose the motion to investigate a bit further if this github feature is useful for us  
(11:23) &lt;stenger&gt;+1  
(11:23) &lt;tfr42&gt;+1  
(11:25) &lt;copierrj&gt;+1  
(11:26) &lt;tfr42&gt;Thanks  
(11:26) &lt;tfr42&gt;I will check further ...  
(11:26) &lt;tfr42&gt;OK then Issue https://github.com/deegree/deegree3/issues/1017  
(11:28) &lt;tfr42&gt;It requires that every JDBC connection needs the update from  
(11:28) &lt;tfr42&gt;"org.apache.commons.dbcp.BasicDataSource to "org.apache.commons.dbcp2.BasicDataSource  
(11:32) &lt;copierrj&gt;https://github.com/brettwooldridge/HikariCP  
(11:32) &lt;copierrj&gt;https://github.com/wwadge/bonecp  
(11:33) &lt;tfr42&gt;Interesting comparision on https://github.com/brettwooldridge/HikariCP#jmh-benchmarks-checkered_flag  
(11:39) &lt;tfr42&gt;Regarding issue #1017 a pull request should also contain an improved error handling when the wrong version is used  
(11:42) &lt;tfr42&gt;Next topic CfP next FOSSGIS 2020 conference https://pretalx.com/fossgis2020/talk/review/V978UASXPBZXFZJAQTK7V7CLZZCLTLSH  
(11:44) &lt;stenger&gt;https://oaf.lat-lon.de/deegree-services-oaf/  
(11:58) &lt;tfr42&gt;overview of current implementions https://github.com/opengeospatial/ogcapi-features/blob/master/implementations.md#implementations-1  
(12:01) &lt;tfr42&gt;Ok, then let's continue in 2 weeks  
(12:01) &lt;tfr42&gt;"PR only" ;-)  
(12:01) &lt;copierrj&gt;+1  
(12:01) &lt;stenger&gt;+1  