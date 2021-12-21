# TMC Meeting Minutes 2021-12-15

(18:00) &lt;StephanR&gt;Hi  
(18:00) &lt;stenger&gt;Hi  
(18:01) - copierrj joined  
(18:01) &lt;copierrj&gt;hi  
(18:01) &lt;StephanR&gt;Hi  
(18:01) &lt;StephanR&gt;https://meet.google.com/swu-nqwc-pgz  
(18:02) &lt;tfr42&gt;hi  
(18:04) &lt;tfr42&gt;let's start  
(18:04) &lt;tfr42&gt;what is on our agenda  
(18:04) &lt;tfr42&gt;release 3.4.20 is out  
(18:04) &lt;tfr42&gt;upgrade log4j v1 to v2  
(18:04) &lt;tfr42&gt;open pull requests  
(18:07) &lt;tfr42&gt;https://github.com/deegree/deegree3/releases/tag/deegree-3.4.20 has been published  
(18:11) &lt;tfr42&gt;The wiki page contains an updated checklist for releasing deegree: https://github.com/deegree/deegree3/wiki/Releasing-deegree  
(18:13) &lt;tfr42&gt;I will send out the email with the release note  
(18:14) &lt;tfr42&gt;The urgend CVE about log4j  
(18:15) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/976  
(18:18) &lt;tfr42&gt;states that deegree webservices is not affected by  CVE-2021-44228 but uses an outdated and not maintained log4j version  
(18:20) &lt;copierrj&gt;(btw: new infra issue: https://github.com/deegree/infrastructure/issues/31, to be discussed in a later meeting)  
(18:26) &lt;StephanR&gt;See also how geoserver handles their dependecy to log4j 1.2 see http://geoserver.org/announcements/2021/12/13/logj4-rce-statement.html  
(18:27) &lt;StephanR&gt;Geoserver created a reduced dependency to log4j1.2 without remote classes  
(18:43) &lt;tfr42&gt;The PR https://github.com/deegree/deegree3/pull/1247 contains the upgrade from log4j v1 to log4j v2 2.16.0  
(18:46) &lt;copierrj&gt;new related issue: https://github.com/deegree/deegree3/issues/1248  
(18:46) &lt;copierrj&gt;+1  
(18:47) &lt;tfr42&gt;+1  
(18:47) &lt;StephanR&gt;0  
(18:47) &lt;stenger&gt;0  
(18:47) &lt;copierrj&gt;merged  
(18:48) &lt;tfr42&gt;PR https://github.com/deegree/deegree3/pull/1148  
(18:49) &lt;tfr42&gt;upgrading HTTP client  
(18:49) &lt;copierrj&gt;+1  
(18:49) &lt;tfr42&gt;+1  
(18:49) &lt;StephanR&gt;+1  
(18:49) &lt;stenger&gt;+1  
(18:49) &lt;copierrj&gt;merged  
(18:50) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1243  
(18:52) &lt;copierrj&gt;+1  
(18:52) &lt;stenger&gt;+1  
(18:52) &lt;tfr42&gt;+1  
(18:52) &lt;StephanR&gt;+1  
(18:52) &lt;copierrj&gt;merged  
(18:52) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1244  
(18:59) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1249  
(18:59) &lt;copierrj&gt;+1  
(18:59) &lt;stenger&gt;+1  
(18:59) &lt;StephanR&gt;+1  
(18:59) &lt;tfr42&gt;+1  
(18:59) &lt;copierrj&gt;now vote on https://github.com/deegree/deegree3/pull/1244  
(18:59) &lt;stenger&gt;+1  
(18:59) &lt;tfr42&gt;+1  
(18:59) &lt;copierrj&gt;+1  
(19:00) &lt;StephanR&gt;+1 (replaces #1243)  
(19:00) &lt;StephanR&gt;merged  
(19:01) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1239  
(19:02) &lt;StephanR&gt;+1  
(19:02) &lt;tfr42&gt;+1  
(19:02) &lt;stenger&gt;+1  
(19:03) &lt;copierrj&gt;+1  
(19:03) &lt;copierrj&gt;merged  
(19:04) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1240  
(19:04) &lt;copierrj&gt;+1  
(19:04) &lt;StephanR&gt;+1  
(19:04) &lt;stenger&gt;+1  
(19:04) &lt;tfr42&gt;+1  
(19:05) &lt;copierrj&gt;merged  
(19:05) &lt;stenger&gt;https://github.com/deegree/deegree3/pull/1241  
(19:05) &lt;tfr42&gt;+1  
(19:05) &lt;copierrj&gt;+1  
(19:05) &lt;StephanR&gt;+1  
(19:05) &lt;stenger&gt;+1  
(19:05) &lt;copierrj&gt;merged  
(19:06) &lt;tfr42&gt;shall we go for version 3.4.21?  
(19:06) &lt;stenger&gt;+1  
(19:06) &lt;StephanR&gt;+1  
(19:06) &lt;tfr42&gt;+1  
(19:06) &lt;copierrj&gt;+1  
(19:07) &lt;tfr42&gt;Next meeting?  
(19:08) &lt;tfr42&gt;5th January 2021, 18:00 CET  
(19:08) &lt;copierrj&gt;+1  
(19:08) &lt;StephanR&gt;+1  
(19:09) &lt;stenger&gt;+1  
