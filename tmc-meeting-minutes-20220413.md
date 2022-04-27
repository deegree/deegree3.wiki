# TMC Meeting Minutes 2022-04-13

(16:38) - You are now in #deegree  
(16:59) - stenger joined  
(16:59) &lt;stenger&gt;Hi  
(16:59) &lt;StephanR&gt;Hi  
(17:00) &lt;StephanR&gt;https://meet.google.com/nah-fwpm-gnm  
(17:00) - copierrj joined  
(17:01) &lt;copierrj&gt;hi  
(17:01) &lt;tfr42&gt;hi  
(17:01) &lt;StephanR&gt;https://meet.google.com/nah-fwpm-gnm  
(17:02) - Guest54 joined  
(17:02) - Guest54 quit (Client Quit)  
(17:03) - JulianZilz joined  
(17:04) &lt;tfr42&gt;Ok, then let's start  
(17:04) &lt;tfr42&gt;Any open issues from last meeting?  
(17:04) &lt;tfr42&gt;https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20220330  
(17:05) &lt;tfr42&gt;No open tasks  
(17:06) &lt;tfr42&gt;So , what is on our agenda for today?  
(17:06) &lt;tfr42&gt;Date and place for the f2f meeting to get 3.5 Release done  
(17:07) &lt;StephanR&gt;Spring CVE PR#1301  
(17:07) &lt;tfr42&gt;status of v.3.4.28  
(17:08) &lt;tfr42&gt;OGC Compliance Badge for deegree  
(17:09) &lt;tfr42&gt;Open PR for deegree3 and deegree-ogcapi  
(17:09) &lt;tfr42&gt;That's it for now  
(17:09) &lt;tfr42&gt;Let's start with the code sprint   
(17:12) &lt;tfr42&gt;Unfortunately the date and time we would like to meet at the LinuxHotel is not possible  
(17:12) &lt;tfr42&gt;They offered 15.-17.07. or 29.-31.07. or 12.-14.08.22  
(17:16) &lt;tfr42&gt;Our prefered date was 12-14. May  
(17:18) &lt;tfr42&gt;The German FOSSGIS has planned to have a community meeting at the 01.-03. Juli 2022 at the LinuxHotel  
(17:20) &lt;tfr42&gt;as an alternative option we can check for a vanue around Duisburg or Oberhause  
(17:24) &lt;tfr42&gt;We will check for some venues and send some proposals to the mailing list  
(17:25) &lt;tfr42&gt;Then next topic  
(17:25) &lt;tfr42&gt;Status of v3.4.28  
(17:25) &lt;tfr42&gt;Version has been released  
(17:25) &lt;tfr42&gt;and is available for download  
(17:25) &lt;tfr42&gt;Then next topic  
(17:26) &lt;tfr42&gt;Spring CVE PR#1301  
(17:28) &lt;copierrj&gt;we do not know about any actual way to exploit the issue in deegree but we decided to update spring anyhow because upgrading spring is usually not causing side effects  
(17:28) &lt;tfr42&gt;also  documented in https://github.com/deegree/deegree3/issues/1300  
(17:28) &lt;copierrj&gt;anyhow -&gt; anyway  
(17:30) &lt;stenger&gt;+1  
(17:30) &lt;StephanR&gt;Vote for https://github.com/deegree/deegree3/pull/1301  
(17:30) &lt;copierrj&gt;+1  
(17:30) &lt;stenger&gt;+1  
(17:30) &lt;StephanR&gt;+1  
(17:30) &lt;tfr42&gt;+1  
(17:30) &lt;JulianZilz&gt;+1  
(17:30) &lt;StephanR&gt;merged  
(17:31) &lt;tfr42&gt;Next topic  
(17:31) &lt;tfr42&gt;OGC Compliance Badge for deegree     
(17:33) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/1283 needs to be fixed before renewing the OGC Compliance Badge.  
(17:34) &lt;stenger&gt;The migration of the deegree OGC API Features reference implementation to a deegree server is in progress.  
(17:34) &lt;StephanR&gt;I could assist with deployment for an instance of ogcapi on central.  
(17:34) &lt;tfr42&gt;Ok, then move on to the last topic. Open PR:  
(17:35) &lt;tfr42&gt;Let's start with deegree OGC API Features   
(17:35) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/16  
(17:37) &lt;StephanR&gt;+1  
(17:37) &lt;copierrj&gt;+1  
(17:37) &lt;tfr42&gt;+1  
(17:37) &lt;stenger&gt;+1  
(17:37) &lt;StephanR&gt;merged  
(17:38) &lt;tfr42&gt;I will restart the build jobs for the other open PR  
(17:38) &lt;tfr42&gt;meanwhile we can continue with deegree PR  
(17:39) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1290  
(17:41) &lt;copierrj&gt;+1  
(17:41) &lt;tfr42&gt;+1  
(17:41) &lt;StephanR&gt;+1  
(17:41) &lt;stenger&gt;+1  
(17:42) &lt;StephanR&gt;merged  
(17:42) - copierrj quit (Quit: Client closed)  
(17:42) - copierrj joined  
(17:42) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1304  
(17:43) &lt;tfr42&gt;needs rebase  
(17:43) &lt;tfr42&gt;sorr  
(17:43) &lt;tfr42&gt;sorry  
(17:44) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/1303  
(17:48) &lt;copierrj&gt;+1  
(17:48) &lt;tfr42&gt;+1  
(17:48) &lt;StephanR&gt;+1  
(17:48) &lt;JulianZilz&gt;+1  
(17:48) &lt;stenger&gt;+1  
(17:48) &lt;StephanR&gt;merged  
(17:48) &lt;tfr42&gt;The build jobs for deegree OAF are all green  
(17:49) &lt;tfr42&gt;shall we vote on those PR first before we continue?  
(17:49) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/21  
(17:50) &lt;copierrj&gt;+1  
(17:50) &lt;stenger&gt;+1  
(17:50) &lt;tfr42&gt;+1  
(17:51) &lt;StephanR&gt;+1  
(17:51) &lt;StephanR&gt;merged  
(17:51) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/22  
(17:52) &lt;copierrj&gt;+1  
(17:52) &lt;stenger&gt;+1  
(17:52) &lt;StephanR&gt;+1  
(17:52) &lt;JulianZilz&gt;+1  
(17:53) &lt;StephanR&gt;merged  
(17:53) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/23  
(17:54) &lt;copierrj&gt;+1  
(17:54) &lt;tfr42&gt;+1  
(17:54) &lt;stenger&gt;+1  
(17:54) &lt;StephanR&gt;+1  
(17:54) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/26  
(17:54) &lt;StephanR&gt;#23 merged  
(17:55) &lt;StephanR&gt;+1  
(17:55) &lt;tfr42&gt;+1  
(17:55) &lt;stenger&gt;+1  
(17:55) &lt;JulianZilz&gt;+1  
(17:55) &lt;copierrj&gt;+1  
(17:55) &lt;StephanR&gt;merged  
(17:55) &lt;tfr42&gt;https://github.com/deegree/deegree-ogcapi/pull/27  
(17:57) &lt;stenger&gt;+1  
(17:57) &lt;tfr42&gt;+1  
(17:57) &lt;StephanR&gt;+1  
(17:57) &lt;copierrj&gt;+1  
(17:57) &lt;StephanR&gt;merged  
(17:57) &lt;tfr42&gt;great  
(17:59) &lt;tfr42&gt;no open pull request for deegree OAF  
(18:01) &lt;tfr42&gt;Shall we prepare a bugfix for deegree webservices v3.4.29  
(18:02) &lt;tfr42&gt;+1  
(18:02) &lt;stenger&gt;+1  
(18:02) &lt;JulianZilz&gt;+1  
(18:02) &lt;copierrj&gt;+-0  
(18:02) &lt;StephanR&gt;+1  
(18:04) &lt;tfr42&gt;Next TMC meeting 27th of April?  
(18:05) &lt;tfr42&gt;or 4th of May 2022 same time?  
(18:05) &lt;StephanR&gt;+1  
(18:05) &lt;stenger&gt;+1  
(18:05) &lt;copierrj&gt;+1  
(18:05) &lt;copierrj&gt;17:00h - 18:00h CET  
(18:07) &lt;JulianZilz&gt;changed schedule because some TMC members were unable to attend on 27th of April  
(18:07) &lt;copierrj&gt;bye  
(18:07) &lt;tfr42&gt;bye  
(18:07) &lt;StephanR&gt;bye  
