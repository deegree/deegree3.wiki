# TMC Infrastructure Meeting Minutes 2021-05-07

(11:00) &lt;stenger&gt;Hi  
(11:01) &lt;tfr42&gt;hi  
(11:02) &lt;StephanR&gt;Hi  
(11:02) &lt;StephanR&gt;https://meet.google.com/cwn-rkqc-eqb  
(11:05) &lt;tfr42&gt;Short status meeting today  
(11:05) &lt;tfr42&gt;Topics  
(11:05) &lt;tfr42&gt;- open issues regarding Server migration  
(11:05) &lt;StephanR&gt;  -&gt; https://github.com/deegree/deegree3/issues/1130  
(11:06) &lt;StephanR&gt;- redirect nexus https://github.com/deegree/infrastructure/pull/19  
(11:09) &lt;tfr42&gt;Proposal to  remove aliases artefacts, drupal and drupal-test from DNS  
(11:09) &lt;tfr42&gt;+1  
(11:10) &lt;StephanR&gt;+1  
(11:10) &lt;stenger&gt;+1  
(11:11) &lt;StephanR&gt;Proposal to also change @ IN A and @ IN AAAA to new central server  
(11:15) &lt;tfr42&gt;+1  
(11:15) &lt;stenger&gt;+1  
(11:15) &lt;StephanR&gt;Regarding #1130 failed WMS-Client Test  
(11:15) &lt;StephanR&gt;Get Capabiltiites requested DTD also contained:  
(11:15) &lt;StephanR&gt;&lt;!DOCTYPE WMT_MS_Capabilities SYSTEM "http://deegree3-demo.deegree.org:80/utah-workspace/services?request=DTD" [&lt;!ELEMENT VendorSpecificCapabilities EMPTY&gt;]&gt;  
(11:16) &lt;StephanR&gt;https://github.com/deegree/deegree3/blob/327e7876b43c3885747840d5edc83df2940bc36a/deegree-core/deegree-core-protocol/deegree-protocol-wms/src/test/java/org/deegree/protocol/wms/client/WMSClientTest.java  
(11:22) &lt;StephanR&gt;change:  
(11:22) &lt;StephanR&gt;@ IN A 136.243.175.5  
(11:22) &lt;StephanR&gt;into:  
(11:22) &lt;StephanR&gt;@ IN AAAA 2a01:4f9:2a:1c10::2  
(11:22) &lt;StephanR&gt;@ IN A 95.216.27.239  
(11:27) &lt;StephanR&gt;regarding directory issue https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/#check-if-file-exists  
(11:30) &lt;tfr42&gt;next meeting in two weeks  
(11:31) &lt;StephanR&gt;+1  
(11:31) &lt;stenger&gt;+1  
(11:31) &lt;tfr42&gt;Friday 2021-05-21  
(11:31) &lt;tfr42&gt;11:00-12:00  
(11:31) &lt;tfr42&gt;bye  
(11:32) &lt;StephanR&gt;regarding the nexus redirect https://github.com/deegree/infrastructure/pull/19/files  
(11:35) &lt;StephanR&gt;i would purpose to test this directly with central  
(11:47) &lt;StephanR&gt;the workaround was deployed and looks good  
(11:47) &lt;StephanR&gt;se you in two weeks  
(11:47) &lt;StephanR&gt;bye  
