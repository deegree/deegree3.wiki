# TMC Infrastructure Meeting Minutes 2021-03-31

(18:01) &lt;tfr42&gt;Hi  
(18:02) &lt;StephanR&gt;Hi  
(18:02) &lt;tfr42&gt;one moment please  
(18:02) &lt;tfr42&gt;will be back in a minute  
(18:02) &lt;StephanR&gt;k  
(18:02) &lt;StephanR&gt;https://meet.google.com/wax-zext-efg  
(18:04) - copierrj joined  
(18:04) &lt;copierrj&gt;hi  
(18:04) &lt;StephanR&gt;Hi  
(18:04) &lt;StephanR&gt;https://meet.google.com/wax-zext-efg  
(18:10) &lt;tfr42&gt;we are running Jenkins 2.263.4  
(18:10) &lt;tfr42&gt;current LTS is Jenkins 2.277.1 LTS  
(18:11) &lt;tfr42&gt;2.277 contains important security fixes as documented in https://www.jenkins.io/changelog-stable/  
(18:12) &lt;tfr42&gt;upgrading to the most recent version failed due to incompatible plugins/configuration  
(18:13) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/8  
(18:14) &lt;copierrj&gt;+1  
(18:18) &lt;StephanR&gt;https://github.com/deegree/deegree.github.io/deployments/activity_log?environment=github-pages  
(18:19) &lt;tfr42&gt;+1  
(18:27) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1130#issuecomment-799591597  
(18:29) &lt;tfr42&gt;PR #8 is merged  
(18:36) &lt;tfr42&gt;for jenkins LTS I do propose to use  
(18:36) &lt;tfr42&gt;https://hub.docker.com/layers/jenkins/jenkins/2.263.4-lts/images/sha256-641eeb472ab94bc89e7e6f2e6d337f4c38a934d707a9f02713bbb1227b3a08dd?context=explore  
(18:37) &lt;StephanR&gt;https://hub.docker.com/_/jenkins  
(18:39) &lt;tfr42&gt;https://github.com/jenkinsci/docker  
(18:40) &lt;tfr42&gt;https://github.com/jenkinsci/docker/blob/master/11/debian/buster/hotspot/Dockerfile  
(18:42) &lt;tfr42&gt;jenkins/jenkins:2.263.4-lts-jdk11  
(18:42) &lt;copierrj&gt;+1  
(18:42) &lt;StephanR&gt;+1  
(18:42) &lt;tfr42&gt;it's a debian based image  
(18:58) &lt;StephanR&gt;Proposal for cite demo database postgis/postgis:9.6-2.5  
(19:09) &lt;copierrj&gt;+1  
(19:10) &lt;StephanR&gt;+1  
(19:19) &lt;tfr42&gt;https://github.com/deegree/infrastructure/pull/9  
(19:21) &lt;StephanR&gt;      - traefik.http.routers.wiki-http-upgrade.entrypoints=http  
(19:21) &lt;StephanR&gt;      - traefik.http.routers.wiki-http-upgrade.rule=Host(`wiki.${TRAEFIK_DOMAIN}`) && Headers(`Upgrade-Insecure-Requests`, `1`)  
(19:21) &lt;StephanR&gt;      - traefik.http.routers.wiki-http-upgrade.middlewares=http-to-https@file  
(19:24) &lt;copierrj&gt;+1  
(19:25) &lt;StephanR&gt;+1 PR9  
(19:26) &lt;tfr42&gt;+1  
(19:40) &lt;StephanR&gt;${DIR_OPT_JENKINS:-/opt/deegree-workspaces}/ogcri:/root/.deegree  
(19:40) &lt;tfr42&gt;Proposal for the mount point for the deegree workspaces  
(19:40) &lt;StephanR&gt;${DIR_OPT_DEEGREE_WORKSPACES:-/opt/deegree-workspaces}/ogcri:/root/.deegree  
(19:48) &lt;copierrj&gt;+1  
(19:48) &lt;tfr42&gt;+1  
(20:02) &lt;StephanR&gt;+1  
(20:14) &lt;copierrj&gt;Next TMC meeting: 9 April 2021 11:00h?  
(20:14) &lt;tfr42&gt;+1  
(20:18) &lt;StephanR&gt;+1  
(20:18) &lt;copierrj&gt;+1  
(20:19) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/10  
(20:20) &lt;copierrj&gt;+1  
(20:20) &lt;tfr42&gt;+1  
(20:20) &lt;StephanR&gt;+1  
(20:32) &lt;copierrj&gt;bye  
(20:34) &lt;StephanR&gt;bye  
