# TMC Meeting Minutes 2021-09-24

(11:01) &lt;stenger&gt;Hi  
(11:01) &lt;tfr42_&gt;Hi  
(11:02) &lt;StephanR&gt;Hi  
(11:03) - copierrj joined  
(11:03) &lt;tfr42_&gt;Hi  
(11:03) &lt;StephanR&gt;https://tel.meet/iph-fusi-xoc  
(11:04) &lt;StephanR&gt;Sry wrong link should be https://meet.google.com/iph-fusi-xoc  
(11:05) - Guest5 joined  
(11:08) &lt;stenger&gt;Hi  
(11:08) &lt;stenger&gt;We have a voice channel: https://meet.google.com/iph-fusi-xoc  
(11:10) &lt;tfr42_&gt;What's on our agenda for today?  
(11:11) &lt;stenger&gt;Three new issues:  
(11:11) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/1182  
(11:11) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/1183  
(11:11) &lt;stenger&gt;https://github.com/deegree/deegree3/issues/1184  
(11:13) &lt;stenger&gt;deegree OGC API:  
(11:14) &lt;stenger&gt;https://github.com/deegree/deegree-ogcapi/pull/1  
(11:14) &lt;stenger&gt;https://github.com/deegree/deegree3/labels/OGCAPI  
(11:18) &lt;tfr42_&gt;About FOSS4G 2021 conference  
(11:19) &lt;tfr42_&gt;Let's start with the issues   
(11:19) &lt;tfr42_&gt;https://github.com/deegree/deegree3/issues/1182  
(11:31) &lt;tfr42_&gt;We set the lable bug for this issue  
(11:32) &lt;tfr42_&gt;Issue will be discussed with OGC  
(11:35) &lt;StephanR&gt;https://github.com/deegree/deegree3/issues/1183  
(11:35) &lt;StephanR&gt;Geoserver for example ignores a missing version for example https://maps1.geosolutionsgroup.com/geoserver/osm/wms?SERVICE=WMS&REQUEST=GetMap&FORMAT=image%2Fpng8&TRANSPARENT=true&LAYERS=osm&tiled=true&STYLES&WIDTH=256&HEIGHT=256&SRS=EPSG%3A3857&BBOX=1487158.8223163895%2C5165920.119625352%2C1526294.5807983999%2C5205055.878107362 is working as well  
(11:39) &lt;tfr42_&gt;We propose to add a configuration flag such as "strict-validation" can enable the required behaviour  
(11:42) &lt;tfr42_&gt;https://github.com/deegree/deegree3/issues/1183 is bug labled   
(11:42) &lt;tfr42_&gt;https://github.com/deegree/deegree3/issues/1184   
(11:43) &lt;tfr42_&gt;is also a bug  
(11:46) &lt;tfr42_&gt;issues will be discussed on OSGeo standards mailing list as well  
(11:55) &lt;tfr42_&gt;The root cause of the failing integration tests for WMTS/WMS is related to a deviation in the similarity tests for image data  
(11:55) &lt;tfr42_&gt;needs to be investigated further  
(11:58) &lt;StephanR&gt;This may or may not be an alternative way of comparsion of images https://github.com/romankh3/usage-image-comparison  
(11:59) &lt;StephanR&gt;@copierrj was this the requested renderer ? https://github.com/bourgesl/marlin-renderer  
(11:59) &lt;tfr42_&gt;OK  
(12:00) &lt;tfr42_&gt;Let's move to https://github.com/deegree/deegree3/labels/OGCAPI   
(12:00) &lt;tfr42_&gt;The firste PR with the contribution is available  
(12:00) &lt;tfr42_&gt;https://github.com/deegree/deegree-ogcapi/pull/1  
(12:01) &lt;copierrj&gt;+1  
(12:01) &lt;stenger&gt;+1  
(12:01) &lt;tfr42_&gt;+1  
(12:01) &lt;StephanR&gt;+1  
(12:02) &lt;tfr42_&gt;nuild jobs https://buildserver.deegree.org/view/deegree-ogcapi/  
(12:03) &lt;tfr42_&gt;The link between Github and jenkins still needs to be configured  
(12:04) &lt;tfr42_&gt;For the demo we will build a new snapshot from master https://github.com/deegree/deegree-ogcapi  
(12:04) &lt;copierrj&gt;PR is merged  
(12:04) &lt;tfr42_&gt;PR for deegree webservices  
(12:04) &lt;tfr42_&gt;https://github.com/deegree/deegree3/pull/1166  
(12:06) &lt;copierrj&gt;+1  
(12:06) &lt;StephanR&gt;+1  
(12:06) &lt;stenger&gt;+1  
(12:06) &lt;tfr42_&gt;+1  
(12:06) &lt;tfr42_&gt;https://github.com/deegree/deegree3/pull/1185  
(12:07) &lt;tfr42_&gt;is enabling the sponsor link  
(12:08) &lt;copierrj&gt;+1  
(12:08) &lt;stenger&gt;+1  
(12:08) &lt;StephanR&gt;+1  
(12:08) &lt;tfr42_&gt;+1  
(12:09) - Guest5 quit (Quit: Client closed)  
(12:10) &lt;copierrj&gt;next meeting 8th of October?  
(12:10) &lt;stenger&gt;+1  
(12:10) &lt;tfr42_&gt;+1  
(12:10) &lt;copierrj&gt;11:00h CET  
(12:10) &lt;StephanR&gt;+1  
(12:10) &lt;copierrj&gt;+1  
(12:11) &lt;tfr42_&gt;Talk to you in 2 weeks  
(12:11) &lt;StephanR&gt;bye  
(12:11) &lt;tfr42_&gt;bye  
(12:11) &lt;stenger&gt;bye  
(12:11) - stenger quit (Quit: Client closed)  
