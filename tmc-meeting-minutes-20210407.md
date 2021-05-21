# TMC Infrastructure Meeting Minutes 2021-04-07

(18:00) &lt;StephanR&gt;Hi  
(18:02) - copierrj joined  
(18:02) &lt;copierrj&gt;hi  
(18:02) &lt;StephanR&gt;Hi  
(18:02) &lt;StephanR&gt;https://meet.google.com/bwv-ahzb-axv  
(18:07) &lt;StephanR&gt;Just uploaded the meeting minutes from last week https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20210331  
(18:10) &lt;tfr42&gt;hi  
(18:10) &lt;StephanR&gt;Hi  
(18:17) - copierrj quit (Quit: Connection closed)  
(18:18) - copierrj joined  
(18:39) &lt;StephanR&gt;var/wps/wps_output_155a5755430  
(18:39) &lt;StephanR&gt;var/wps/wps_output_15f5e7fe894.mimeinfo  
(18:45) &lt;StephanR&gt;root@plaza:/home/demo/tomcat_demo/webapps# ls -la */WEB-INF/lib/deegree-services-wms-*.jar  
(18:45) &lt;StephanR&gt;-rw-r--r-- 1 demo demo 238988 Feb 11  2015 csw-workspace/WEB-INF/lib/deegree-services-wms-3.3.14.jar  
(18:45) &lt;StephanR&gt;-rw-r--r-- 1 demo demo 238988 Feb 11  2015 inspire-workspace/WEB-INF/lib/deegree-services-wms-3.3.14.jar  
(18:45) &lt;StephanR&gt;-rw-r--r-- 1 demo demo 240432 May  1  2015 utah-workspace/WEB-INF/lib/deegree-services-wms-3.3.15.jar  
(18:45) &lt;StephanR&gt;-rw-r--r-- 1 demo demo 238988 Feb 11  2015 wps-workspace/WEB-INF/lib/deegree-services-wms-3.3.14.jar  
(18:45) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1060  
(19:17) - copierrj quit (Quit: Connection closed)  
(19:37) - copierrj joined  
(19:37) &lt;copierrj&gt;https://github.com/deegree/infrastructure/pull/11  
(19:38) &lt;StephanR&gt;+1  
(19:38) &lt;tfr42&gt;+1  
(19:39) &lt;StephanR&gt;https://github.com/deegree/infrastructure/pull/12/files  
(19:39) &lt;copierrj&gt;+1  
(19:39) &lt;StephanR&gt;+1  
(19:40) &lt;tfr42&gt;+1  
(19:57) &lt;StephanR&gt;demo_1      | [19:45:20] ERROR: [DefaultWorkspace] Unable to build resource RemoteOWSProvider:cascade_utah_geology_wms: Unable to build remote WMS: Request failed with HTTP status 404: Not Found  
(19:57) &lt;StephanR&gt;demo_1      | [19:45:20] ERROR: [DefaultWorkspace] Unable to build resource CoverageProvider:utah_geotiff_dem30: Could not read pyramid configuration file.  
(19:57) &lt;StephanR&gt;demo_1      | [19:45:24] ERROR: [DefaultWorkspace] Unable to build resource CoverageProvider:utah_geotiff_dem90: Could not read pyramid configuration file.  
(19:57) &lt;StephanR&gt;demo_1      | [19:45:26] ERROR: [DefaultWorkspace] Unable to build resource LayerStoreProvider:layer_coverage_utah_dem30: Dependent resource CoverageProvider:utah_geotiff_dem30 failed to initialize.  
(19:57) &lt;StephanR&gt;demo_1      | [19:45:26] ERROR: [XMLSchemaInfoSet] Error determining namespaces from schema component 'null': null  
(19:57) &lt;StephanR&gt;demo_1      | [19:45:26] ERROR: [DefaultWorkspace] Unable to build resource LayerStoreProvider:layer_remotewms_utah_geology: Dependent resource RemoteOWSProvider:cascade_utah_geology_wms failed to initialize.  
(19:57) &lt;StephanR&gt;demo_1      | [19:45:26] ERROR: [DefaultWorkspace] Unable to build resource LayerStoreProvider:layer_coverage_utah_dem90: Dependent resource CoverageProvider:utah_geotiff_dem90 failed to initialize.  
(20:05) &lt;StephanR&gt;Next Infrastructure Meeting 2021-04-14 18:00 ?  
(20:07) &lt;copierrj&gt;+1  
(20:07) &lt;StephanR&gt;+1  
(20:09) &lt;copierrj&gt;bye  
(20:09) &lt;StephanR&gt;bye  
