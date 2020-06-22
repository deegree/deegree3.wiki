# TMC Meeting Minutes 2020-06-19

(11:03) &lt;tfr42&gt;Voice chat for today https://hangouts.google.com/call/QMuh0PXEAsvCX4NFGAxyACEI  
(11:06) &lt;tfr42&gt;Meeting minutes from last TMC meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20200605  
(11:07) &lt;copierrj&gt;@StephanR are you joining the voice chat?  
(11:07) &lt;tfr42&gt;What is on our agenda for today?  
(11:07) &lt;copierrj&gt;metadata.xml  
(11:07) &lt;copierrj&gt;(= leftover from last meeting)  
(11:08) &lt;tfr42&gt;OSGeoLive 14.0 schedule and upgrade to recent deegree version https://docs.google.com/spreadsheets/d/1kO6zzmLFfprZGgp5x7Sjwi-EVN6NTGDR4KXvFVtNpR0/edit?hl=en_GB&hl=en_GB#gid=0  
(11:10) &lt;StephanR&gt;https://github.com/deegree/deegree3/pull/1048  
(11:12) &lt;copierrj&gt;PRs  
(11:12) &lt;copierrj&gt;perhaps have a look at https://github.com/deegree/deegree3/pull/1068 ?  
(11:14) &lt;tfr42&gt;Let's start with metadata.xml and it's usage  
(11:15) &lt;tfr42&gt;to be clarified if this file is still recognized in current version of deegree  
(11:16) &lt;copierrj&gt;https://download.deegree.org/documentation/3.4.13/html/#anchor-configuration-service-metadata  
(11:17) &lt;tfr42&gt;The documentation says: "You may wonder why the main.xml and metadata.xml files are not considered as web service resource files. These two filenames are reserved and treated specifically. See Web services for details."  
(11:26) &lt;tfr42&gt;I do propose to update the documentation that "metadata.xml" is a reserved file name but currently not recognized as a configuration file.  
(11:26) &lt;StephanR&gt;+1  
(11:26) &lt;copierrj&gt;+1  
(11:27) &lt;tfr42&gt;Ok, I will prepare a PR with update to the documentation  
(11:32) &lt;tfr42&gt;Next topic OSGeo Live 14.0  
(11:32) &lt;tfr42&gt;If've updated the https://docs.google.com/spreadsheets/d/1Q5BaEgQtgw4O1bXyeWMlM8XtAOhUgcjZ7Y2O0FZc2H0/edit#gid=430477653 to use of deegree 3.4.12  
(11:35) &lt;tfr42&gt;I've updated both forks of https://github.com/deegree/OSGeoLive and https://github.com/deegree/OSGeoLive-Doc uunder the deegree organisation  
(11:37) &lt;tfr42&gt;I do propose to update to 3.4.12 which is then also in sync with OGC compliance badge  
(11:37) &lt;tfr42&gt;I willing to provide the PR  
(11:37) &lt;copierrj&gt;+1  
(11:38) &lt;StephanR&gt;+1  
(11:40) &lt;tfr42&gt;Next topic PR #1048  
(11:40) &lt;StephanR&gt;https://buildserver.deegree.org/blue/organizations/jenkins/deegree-3.4%2Fpull-request/detail/PR-1048/5/pipeline  
(11:41) - stenger joined  
(11:43) &lt;StephanR&gt;i think one of the remoteows are the issue https://github.com/deegree/deegree3/tree/master/deegree-tests/deegree-wmts-tests/src/main/webapp/WEB-INF/workspace/datasources/remoteows  
(11:44) - tfr42 quit (Remote host closed the connection)  
(11:45) &lt;StephanR&gt;LAYER=remotewms_gif  
(11:46) &lt;StephanR&gt;&lt;TileLayer&gt;  
(11:46) &lt;StephanR&gt;    &lt;l:Name&gt;remotewms_gif&lt;/l:Name&gt;  
(11:46) &lt;StephanR&gt;    &lt;d:Title&gt;IT tile layer remotewms, GIF -&gt; PNG recoded&lt;/d:Title&gt;  
(11:46) &lt;StephanR&gt;    &lt;TileDataSet tileStoreId="remotewms_gif"&gt;remotewms_gif&lt;/TileDataSet&gt;  
(11:46) &lt;StephanR&gt;  &lt;/TileLayer&gt;  
(11:46) - tfr42 joined  
(11:46) &lt;StephanR&gt;RemoteWMSId&gt;utah&lt;/RemoteWMSId  
(11:47) &lt;StephanR&gt;http://deegree3-demo.deegree.org/utah-workspace/services?request=GetCapabilities&amp;service=WMS&amp;version=1.1.1"  
(11:47) &lt;StephanR&gt;&lt;TileDataSet&gt;  
(11:47) &lt;StephanR&gt;    &lt;Identifier&gt;remotewms_gif&lt;/Identifier&gt;  
(11:47) &lt;StephanR&gt;    &lt;TileMatrixSetId&gt;utah&lt;/TileMatrixSetId&gt;  
(11:47) &lt;StephanR&gt;    &lt;OutputFormat&gt;image/png&lt;/OutputFormat&gt;  
(11:47) &lt;StephanR&gt;    &lt;RequestParams&gt;  
(11:47) &lt;StephanR&gt;      &lt;!-- [1] Comma-separated list of layer names --&gt;  
(11:47) &lt;StephanR&gt;      &lt;Layers&gt;orthophoto,dominantvegetation&lt;/Layers&gt;  
(11:47) &lt;StephanR&gt;      &lt;!-- [0..1] Comma-separated list of styles --&gt;  
(11:47) &lt;StephanR&gt;      &lt;Styles&gt;default,default&lt;/Styles&gt;  
(11:47) &lt;StephanR&gt;      &lt;!-- [1] Image format --&gt;  
(11:47) &lt;StephanR&gt;      &lt;Format&gt;image/gif&lt;/Format&gt;  
(11:47) &lt;StephanR&gt;      &lt;CRS&gt;EPSG:26912&lt;/CRS&gt;  
(11:47) &lt;StephanR&gt;    &lt;/RequestParams&gt;  
(11:47) &lt;StephanR&gt;  &lt;/TileDataSet&gt;  
(11:47) - orwell.freenode.net: *** Message to #deegree throttled due to flooding  
(11:47) - orwell.freenode.net: *** Message to #deegree throttled due to flooding  
(11:56) &lt;tfr42&gt;I've restarted the build Job http://buildserver.deegree.org/view/All/job/deegree-3.4/job/pull-request/view/change-requests/job/PR-1048/6/  
(11:57) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1068  
(12:08) &lt;tfr42&gt;to be continued next meeting  
(12:08) &lt;tfr42&gt;Next meeting 3rd of July, 11-12 CEST  
(12:08) &lt;copierrj&gt;+1  
(12:08) &lt;StephanR&gt;+1  
(12:09) &lt;stenger&gt;+1  
(12:09) &lt;tfr42&gt;Ok, that's it for today, thanks  
(12:09) &lt;tfr42&gt;bye  
(12:09) &lt;copierrj&gt;bte  
(12:09) &lt;copierrj&gt;bye  
(12:09) &lt;StephanR&gt;bye  