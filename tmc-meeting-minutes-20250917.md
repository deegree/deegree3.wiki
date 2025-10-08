# Meeting Minutes 2025-09-17

(15:00) &lt;dstenger&gt; Hi  
(15:01) &lt;julianzz98&gt; hi  
(15:03) &lt;tfr82&gt; Hello and welcome to our TMC meeting  
(15:03) &lt;tfr82&gt; Please join https://meet.google.com/vcp-jvsj-eam for voice channel  
(15:04) &lt;copierrj&gt; hi  
(15:04) &lt;tfr82&gt; Please join https://meet.google.com/vcp-jvsj-eam  
(15:06) &lt;tfr82&gt; What is on our agenda for today?  
(15:07) &lt;tfr82&gt; Any open tasks from last meeting?  
(15:07) &lt;tfr82&gt; https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250903  
(15:12) &lt;tfr82&gt; Left over from last meeting is the publish job for deegree ogcapi. This needs still to be done.  
(15:14) &lt;tfr82&gt; The schemas for deegree ogcapi are missing: https://schemas.deegree.org/ogcapi/  
(15:14) &lt;tfr82&gt; Same for the documentation under https://download.deegree.org/documentation/  
(15:16) &lt;tfr82&gt; https://download.deegree.org/ogcapi/documentation/  
(15:18) &lt;tfr82&gt; Ok, let's keep the https://download.deegree.org/ogcapi/documentation/ for deegree ogcapi  
(15:20) &lt;tfr82&gt; Which will be a temporary solution anyway. As we want to integrate deegree ogcapi into the main project deegree webservices.  
(15:20) &lt;dstenger&gt; +1  
(15:20) &lt;copierrj&gt; +1  
(15:20) &lt;tfr82&gt; +1  
(15:20) &lt;julianzz98&gt; +1  
(15:22) &lt;tfr82&gt; Then all releases have been published and tested.  
(15:22) &lt;tfr82&gt; Posts on  
(15:22) &lt;tfr82&gt; https://fosstodon.org/@deegree  
(15:22) &lt;tfr82&gt; https://bsky.app/profile/osgeo-deegree.bsky.social  
(15:23) &lt;tfr82&gt; There is one issue about the Primefaces library  
(15:23) &lt;tfr82&gt; https://github.com/deegree/deegree3/issues/1868  
(15:23) &lt;log-bot_&gt; deegree3#1868 Upgrade Primefaces to version 15 with community support [console,dependencies]  
(15:23) &lt;log-bot_&gt; deegree3#1868  tfr42 opened this issue on 2025-09-09 15:14 * updated 2025-09-09 15:16 * 0 comments  
(15:31) &lt;tfr82&gt; Some work needs to be done to integrate the new Primefaces version 15 with the new themes (CSS) styles available.  
(15:31) &lt;tfr82&gt; Contributions are welcome ...  
(15:33) &lt;julianzz98&gt; I will try to look into it!  
(15:36) &lt;tfr82&gt; Thanks!  
(15:40) &lt;tfr82&gt; What is next on our agenda?  
(15:41) &lt;tfr82&gt; Short status about code sprint.  
(15:42) &lt;tfr82&gt; The UPH in Essen has sent an offer. A room for ab to 10 people is available from 15. - 17.10.2025.  
(15:48) &lt;dstenger&gt; I am fine with the UPH in Essen  
(15:48) &lt;dstenger&gt; +1  
(15:48) &lt;julianzz98&gt; +1  
(15:49) &lt;copierrj&gt; +1  
(15:49) &lt;copierrj&gt; https://github.com/deegree/deegree3/issues/1868#issuecomment-3303614533  
(15:49) &lt;log-bot_&gt; deegree3#1868 Upgrade Primefaces to version 15 with community support [console,dependencies]  
(15:49) &lt;log-bot_&gt; deegree3#1868  tfr42 opened this issue on 2025-09-09 15:14 * updated 2025-09-17 15:48 * 1 comments  
(15:50) &lt;tfr82&gt; For this time I do propose that we are not taking the full service breakfast and lunch included. So everyone has to take care himself about food.  
(15:50) &lt;copierrj&gt; +1  
(15:51) &lt;tfr82&gt; Shall we continue with open PR?  
(15:51) &lt;tfr82&gt; First deegree webservices:  
(15:51) &lt;tfr82&gt; https://github.com/deegree/deegree3/pull/1867  
(15:51) &lt;log-bot_&gt; deegree3#1867 Updated security policy [website,documentation]  
(15:51) &lt;log-bot_&gt; deegree3#1867  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/updatedSecurityPolicy-1464  
(15:51) &lt;log-bot_&gt; deegree3#1867  build success at 2025-09-05 14:33 see https://buildserver.deegree.org/job/pull-request/job/PR-1867/1/display/redirect  
(15:52) &lt;copierrj&gt; +1  
(15:52) &lt;tfr82&gt; +1  
(15:52) &lt;julianzz98&gt; +1  
(15:52) &lt;dstenger&gt; +1  
(15:53) &lt;copierrj&gt; merged  
(15:54) &lt;tfr82&gt; https://github.com/deegree/deegree3/pull/1866  
(15:54) &lt;log-bot_&gt; deegree3#1866 Upgraded dependencies (3.5) [dependencies]  
(15:54) &lt;log-bot_&gt; deegree3#1866  tfr42 wants to merge 3 commits (1 files) from lat-lon:fix/dependencies3.5-1825  
(15:54) &lt;log-bot_&gt; deegree3#1866  build success at 2025-09-08 12:33 see https://buildserver.deegree.org/job/pull-request/job/PR-1866/2/display/redirect  
(15:55) &lt;copierrj&gt; +1  
(15:56) &lt;dstenger&gt; +1  
(15:56) &lt;tfr82&gt; +1 (description updated about primefaces)  
(15:57) &lt;copierrj&gt; merged  
(15:58) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/1864  
(15:58) &lt;log-bot_&gt; deegree3#1864 Fix unremoved tmp file (3.6) [bug,WFS]  
(15:58) &lt;log-bot_&gt; deegree3#1864  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/resetBuffer-742-3.6  
(15:58) &lt;log-bot_&gt; deegree3#1864  build success at 2025-09-04 23:09 see https://buildserver.deegree.org/job/pull-request/job/PR-1864/3/display/redirect  
(15:59) &lt;dstenger&gt; and backport for 3.5: https://github.com/deegree/deegree3/pull/1865  
(15:59) &lt;log-bot_&gt; deegree3#1865 Fix unremoved tmp file (3.5) [bug,WFS]  
(15:59) &lt;log-bot_&gt; deegree3#1865  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/resetBuffer-742-3.5  
(15:59) &lt;log-bot_&gt; deegree3#1865  build error at 2025-09-04 21:36 see https://buildserver.deegree.org/job/pull-request/job/PR-1865/2/display/redirect  
(16:03) &lt;copierrj&gt; +1  
(16:04) &lt;julianzz98&gt; +1  
(16:04) &lt;dstenger&gt; +1 (for both)  
(16:04) &lt;tfr82&gt; +1  
(16:05) &lt;tfr82&gt; Please join me on https://meet.google.com/dfb-wnqn-txi  
(16:08) &lt;copierrj&gt; both merged  
(16:09) &lt;tfr82&gt; https://github.com/deegree/deegree3/pull/1850 and https://github.com/deegree/deegree3/pull/1849 are postponed to the next meeting.  
(16:09) &lt;log-bot_&gt; deegree3#1850  Fixes nil properties in GeoJSON (3.5) [bug,WFS,OGCAPI,core]  
(16:09) &lt;log-bot_&gt; deegree3#1850  lgoltz wants to merge 2 commits (2 files) from lat-lon:fix/nilPropertiesGeoJson-512-3.5  
(16:09) &lt;log-bot_&gt; deegree3#1850  build success at 2025-09-04 21:46 see https://buildserver.deegree.org/job/pull-request/job/PR-1850/6/display/redirect  
(16:09) &lt;log-bot_&gt; deegree3#1849 Fixes nil properties in GeoJSON (3.6) [bug,WFS,OGCAPI,core]  
(16:09) &lt;log-bot_&gt; deegree3#1849  lgoltz wants to merge 2 commits (2 files) from lat-lon:fix/nilPropertiesGeoJson-512-3.6  
(16:09) &lt;log-bot_&gt; deegree3#1849  build success at 2025-09-04 23:24 see https://buildserver.deegree.org/job/pull-request/job/PR-1849/7/display/redirect  
(16:11) &lt;tfr82&gt; I would propose to wait for the PR to resolve the Primefaces issue before we build a new release #1868.  
(16:13) &lt;tfr82&gt; So, I would propose to wait for the 3.5 line as well  
(16:13) &lt;copierrj&gt; ok  
(16:14) &lt;dstenger&gt; +1  
(16:14) &lt;copierrj&gt; let's do a release in two weeks  
(16:14) &lt;tfr82&gt; Ok, i do agree  
(16:15) &lt;tfr82&gt; I will prepare a PR with the upgrade of Primefaces version 15  
(16:16) &lt;copierrj&gt; 8th of oktober  
(16:16) &lt;copierrj&gt; 17:00h CET  
(16:16) &lt;copierrj&gt; next meeting  
(16:16) &lt;tfr82&gt; +1  
(16:16) &lt;copierrj&gt; +1  
(16:16) &lt;dstenger&gt; +1  
(16:16) &lt;julianzz98&gt; +1  
(16:17) &lt;tfr82&gt; Thank you  
(16:17) &lt;copierrj&gt; bye  
(16:17) &lt;tfr82&gt; Talk to you in 3 (!) weeks  
(16:17) &lt;tfr82&gt; bye  
(16:17) &lt;julianzz98&gt; bye  
(16:19) &lt;dstenger&gt; Bye  
root@orion:/srv/deegree-log-bot/logs# cat chat_deegree.20250917.log  
(15:00) &lt;dstenger&gt; Hi  
(15:01) &lt;julianzz98&gt; hi  
(15:03) &lt;tfr82&gt; Hello and welcome to our TMC meeting  
(15:03) &lt;tfr82&gt; Please join https://meet.google.com/vcp-jvsj-eam for voice channel  
(15:04) &lt;copierrj&gt; hi  
(15:04) &lt;tfr82&gt; Please join https://meet.google.com/vcp-jvsj-eam  
(15:06) &lt;tfr82&gt; What is on our agenda for today?  
(15:07) &lt;tfr82&gt; Any open tasks from last meeting?  
(15:07) &lt;tfr82&gt; https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20250903  
(15:12) &lt;tfr82&gt; Left over from last meeting is the publish job for deegree ogcapi. This needs still to be done.  
(15:14) &lt;tfr82&gt; The schemas for deegree ogcapi are missing: https://schemas.deegree.org/ogcapi/  
(15:14) &lt;tfr82&gt; Same for the documentation under https://download.deegree.org/documentation/  
(15:16) &lt;tfr82&gt; https://download.deegree.org/ogcapi/documentation/  
(15:18) &lt;tfr82&gt; Ok, let's keep the https://download.deegree.org/ogcapi/documentation/ for deegree ogcapi  
(15:20) &lt;tfr82&gt; Which will be a temporary solution anyway. As we want to integrate deegree ogcapi into the main project deegree webservices.  
(15:20) &lt;dstenger&gt; +1  
(15:20) &lt;copierrj&gt; +1  
(15:20) &lt;tfr82&gt; +1  
(15:20) &lt;julianzz98&gt; +1  
(15:22) &lt;tfr82&gt; Then all releases have been published and tested.  
(15:22) &lt;tfr82&gt; Posts on  
(15:22) &lt;tfr82&gt; https://fosstodon.org/@deegree  
(15:22) &lt;tfr82&gt; https://bsky.app/profile/osgeo-deegree.bsky.social  
(15:23) &lt;tfr82&gt; There is one issue about the Primefaces library  
(15:23) &lt;tfr82&gt; https://github.com/deegree/deegree3/issues/1868  
(15:23) &lt;log-bot_&gt; deegree3#1868 Upgrade Primefaces to version 15 with community support [console,dependencies]  
(15:23) &lt;log-bot_&gt; deegree3#1868  tfr42 opened this issue on 2025-09-09 15:14 * updated 2025-09-09 15:16 * 0 comments  
(15:31) &lt;tfr82&gt; Some work needs to be done to integrate the new Primefaces version 15 with the new themes (CSS) styles available.  
(15:31) &lt;tfr82&gt; Contributions are welcome ...  
(15:33) &lt;julianzz98&gt; I will try to look into it!  
(15:36) &lt;tfr82&gt; Thanks!  
(15:40) &lt;tfr82&gt; What is next on our agenda?  
(15:41) &lt;tfr82&gt; Short status about code sprint.  
(15:42) &lt;tfr82&gt; The UPH in Essen has sent an offer. A room for ab to 10 people is available from 15. - 17.10.2025.  
(15:48) &lt;dstenger&gt; I am fine with the UPH in Essen  
(15:48) &lt;dstenger&gt; +1  
(15:48) &lt;julianzz98&gt; +1  
(15:49) &lt;copierrj&gt; +1  
(15:49) &lt;copierrj&gt; https://github.com/deegree/deegree3/issues/1868#issuecomment-3303614533  
(15:49) &lt;log-bot_&gt; deegree3#1868 Upgrade Primefaces to version 15 with community support [console,dependencies]  
(15:49) &lt;log-bot_&gt; deegree3#1868  tfr42 opened this issue on 2025-09-09 15:14 * updated 2025-09-17 15:48 * 1 comments  
(15:50) &lt;tfr82&gt; For this time I do propose that we are not taking the full service breakfast and lunch included. So everyone has to take care himself about food.  
(15:50) &lt;copierrj&gt; +1  
(15:51) &lt;tfr82&gt; Shall we continue with open PR?  
(15:51) &lt;tfr82&gt; First deegree webservices:  
(15:51) &lt;tfr82&gt; https://github.com/deegree/deegree3/pull/1867  
(15:51) &lt;log-bot_&gt; deegree3#1867 Updated security policy [website,documentation]  
(15:51) &lt;log-bot_&gt; deegree3#1867  tfr42 wants to merge 1 commits (1 files) from lat-lon:fix/updatedSecurityPolicy-1464  
(15:51) &lt;log-bot_&gt; deegree3#1867  build success at 2025-09-05 14:33 see https://buildserver.deegree.org/job/pull-request/job/PR-1867/1/display/redirect  
(15:52) &lt;copierrj&gt; +1  
(15:52) &lt;tfr82&gt; +1  
(15:52) &lt;julianzz98&gt; +1  
(15:52) &lt;dstenger&gt; +1  
(15:53) &lt;copierrj&gt; merged  
(15:54) &lt;tfr82&gt; https://github.com/deegree/deegree3/pull/1866  
(15:54) &lt;log-bot_&gt; deegree3#1866 Upgraded dependencies (3.5) [dependencies]  
(15:54) &lt;log-bot_&gt; deegree3#1866  tfr42 wants to merge 3 commits (1 files) from lat-lon:fix/dependencies3.5-1825  
(15:54) &lt;log-bot_&gt; deegree3#1866  build success at 2025-09-08 12:33 see https://buildserver.deegree.org/job/pull-request/job/PR-1866/2/display/redirect  
(15:55) &lt;copierrj&gt; +1  
(15:56) &lt;dstenger&gt; +1  
(15:56) &lt;tfr82&gt; +1 (description updated about primefaces)  
(15:57) &lt;copierrj&gt; merged  
(15:58) &lt;dstenger&gt; https://github.com/deegree/deegree3/pull/1864  
(15:58) &lt;log-bot_&gt; deegree3#1864 Fix unremoved tmp file (3.6) [bug,WFS]  
(15:58) &lt;log-bot_&gt; deegree3#1864  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/resetBuffer-742-3.6  
(15:58) &lt;log-bot_&gt; deegree3#1864  build success at 2025-09-04 23:09 see https://buildserver.deegree.org/job/pull-request/job/PR-1864/3/display/redirect  
(15:59) &lt;dstenger&gt; and backport for 3.5: https://github.com/deegree/deegree3/pull/1865  
(15:59) &lt;log-bot_&gt; deegree3#1865 Fix unremoved tmp file (3.5) [bug,WFS]  
(15:59) &lt;log-bot_&gt; deegree3#1865  lgoltz wants to merge 1 commits (1 files) from lat-lon:fix/resetBuffer-742-3.5  
(15:59) &lt;log-bot_&gt; deegree3#1865  build error at 2025-09-04 21:36 see https://buildserver.deegree.org/job/pull-request/job/PR-1865/2/display/redirect  
(16:03) &lt;copierrj&gt; +1  
(16:04) &lt;julianzz98&gt; +1  
(16:04) &lt;dstenger&gt; +1 (for both)  
(16:04) &lt;tfr82&gt; +1  
(16:05) &lt;tfr82&gt; Please join me on https://meet.google.com/dfb-wnqn-txi  
(16:08) &lt;copierrj&gt; both merged  
(16:09) &lt;tfr82&gt; https://github.com/deegree/deegree3/pull/1850 and https://github.com/deegree/deegree3/pull/1849 are postponed to the next meeting.  
(16:09) &lt;log-bot_&gt; deegree3#1850  Fixes nil properties in GeoJSON (3.5) [bug,WFS,OGCAPI,core]  
(16:09) &lt;log-bot_&gt; deegree3#1850  lgoltz wants to merge 2 commits (2 files) from lat-lon:fix/nilPropertiesGeoJson-512-3.5  
(16:09) &lt;log-bot_&gt; deegree3#1850  build success at 2025-09-04 21:46 see https://buildserver.deegree.org/job/pull-request/job/PR-1850/6/display/redirect  
(16:09) &lt;log-bot_&gt; deegree3#1849 Fixes nil properties in GeoJSON (3.6) [bug,WFS,OGCAPI,core]  
(16:09) &lt;log-bot_&gt; deegree3#1849  lgoltz wants to merge 2 commits (2 files) from lat-lon:fix/nilPropertiesGeoJson-512-3.6  
(16:09) &lt;log-bot_&gt; deegree3#1849  build success at 2025-09-04 23:24 see https://buildserver.deegree.org/job/pull-request/job/PR-1849/7/display/redirect  
(16:11) &lt;tfr82&gt; I would propose to wait for the PR to resolve the Primefaces issue before we build a new release #1868.  
(16:13) &lt;tfr82&gt; So, I would propose to wait for the 3.5 line as well  
(16:13) &lt;copierrj&gt; ok  
(16:14) &lt;dstenger&gt; +1  
(16:14) &lt;copierrj&gt; let's do a release in two weeks  
(16:14) &lt;tfr82&gt; Ok, i do agree  
(16:15) &lt;tfr82&gt; I will prepare a PR with the upgrade of Primefaces version 15  
(16:16) &lt;copierrj&gt; 8th of oktober  
(16:16) &lt;copierrj&gt; 17:00h CET  
(16:16) &lt;copierrj&gt; next meeting  
(16:16) &lt;tfr82&gt; +1  
(16:16) &lt;copierrj&gt; +1  
(16:16) &lt;dstenger&gt; +1  
(16:16) &lt;julianzz98&gt; +1  
(16:17) &lt;tfr82&gt; Thank you  
(16:17) &lt;copierrj&gt; bye  
(16:17) &lt;tfr82&gt; Talk to you in 3 (!) weeks  
(16:17) &lt;tfr82&gt; bye  
(16:17) &lt;julianzz98&gt; bye  
(16:19) &lt;dstenger&gt; Bye  