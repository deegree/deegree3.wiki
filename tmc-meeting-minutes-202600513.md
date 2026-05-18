# TMC Meeting Minutes 2026-05-13

(17:01) &lt;dstenger&gt;Hi  
(17:01) &lt;StephanR&gt;Hi  
(17:02) &lt;StephanR&gt;https://meet.google.com/nzo-autr-quq  
(17:03) - tfr42 joined  
(17:05) &lt;dstenger&gt;https://meet.google.com/nzo-autr-quq  
(17:05) - tfr42 quit (Remote host closed the connection)  
(17:05) - tfr42 joined  
(17:06) &lt;tfr42&gt;Hi  
(17:06) &lt;StephanR&gt;Hi  
(17:06) &lt;StephanR&gt;https://meet.google.com/nzo-autr-quq  
(17:08) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/1953  
(17:08) &lt;log-bot&gt;deegree3#1953 Build is failing due to severe error in schema document [blocks release,CI failing,CI and build]  
(17:08) &lt;log-bot&gt;deegree3#1953  tfr42 opened this issue on 2026-05-12 10:30 * updated 2026-05-12 12:02 * 2 comments  
(17:12) &lt;dstenger&gt;Let's check last meetings protocol for leftovers  
(17:15) &lt;StephanR&gt;Chatlog from last meeting https://github.com/deegree/deegree3/wiki/tmc-meeting-minutes-20260429  
(17:17) &lt;dstenger&gt;deegree webservices and deegree ogcapi releases were created and published  
(17:17) &lt;dstenger&gt;Let's collect topics for today's meeting  
(17:17) &lt;dstenger&gt;- Reference implementations  
(17:17) &lt;dstenger&gt;- Blocking issue: https://github.com/deegree/deegree3/issues/1953  
(17:18) - copierrj joined  
(17:18) &lt;copierrj&gt;hi  
(17:18) &lt;StephanR&gt;Hi  
(17:18) &lt;StephanR&gt;https://meet.google.com/nzo-autr-quq  
(17:21) &lt;StephanR&gt;https://buildserver.deegree.org/job/pull-request/job/PR-1949/6/consoleText  
(17:21) &lt;StephanR&gt;https://buildserver.deegree.org/job/pull-request/job/PR-1949/6/consoleText  
(17:21) &lt;StephanR&gt;[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.542 s &lt;&lt;&lt; FAILURE! -- in org.deegree.coverage.raster.integration.CacheFileTest  
(17:21) &lt;StephanR&gt;[ERROR] org.deegree.coverage.raster.integration.CacheFileTest.soleUL0Overlap -- Time elapsed: 0.174 s &lt;&lt;&lt; FAILURE!  
(17:22) &lt;dstenger&gt;Let's start with  
(17:23) &lt;dstenger&gt;https://github.com/deegree/deegree3/issues/1953  
(17:24) &lt;dstenger&gt;Schemas where the error occurs: https://schemas.opengis.net/citygml/1.0/cityGMLBase.xsd -&gt; https://docs.oasis-open.org/election/external/xAL.xsd  
(17:30) &lt;StephanR&gt;WARNING h.ExpressionFactory2$JexlExpression#evaluate: Caught exception evaluating: it.causeCounts.entrySet() in /job/deegree-3.4/job/deegree-3.4-master/org.deegree$deegree-protocol-wfs/lastStableBuild/changes. Reason: java.lang.reflect.InvocationTargetException  
(17:31) &lt;tfr42&gt;https://github.com/deegree/ogc-schemas/blob/master/pom.xml#L7  
(17:35) &lt;copierrj&gt;Files META-INF/MANIFEST.MF and META-INF_new/MANIFEST.MF differ  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml: 3.0  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml/appearance: 3.0  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml/bridge: 3.0  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml/building: 3.0  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml/cityfurniture: 3.0  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml/cityobjectgroup: 3.0  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml: codelistmetadata  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml: construction  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml: dynamizer  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml/generics: 3.0  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml/landuse: 3.0  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml: pointcloud  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml/profiles/base: 3.0  
(17:35) &lt;copierrj&gt;Files META-INF/SCHEMAS_OPENGIS_NET/citygml/ReadMe.txt and META-INF_new/SCHEMAS_OPENGIS_NET/citygml/ReadMe.txt differ  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml/relief: 3.0  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml/transportation: 3.0  
(17:35) &lt;copierrj&gt;Only in META-INF_new/SCHEMAS_OPENGIS_NET/citygml/tunnel: 3.0  
(17:38) &lt;tfr42&gt;PR upgrading the version of ogcschemas https://github.com/deegree/ogc-schemas/pull/3  
(17:38) &lt;log-bot&gt;ogc-schemas#3 Update version and maven plugins [enhancement]  
(17:38) &lt;log-bot&gt;ogc-schemas#3  tfr42 wants to merge 1 commits (1 files) from deegree:fix/upgradeVersionMvnPlugins  
(17:41) &lt;dstenger&gt;        &lt;xs:sequence&gt;  
(17:41) &lt;dstenger&gt;            &lt;xs:element ref="xAL:AddressDetails"/&gt;  
(17:41) &lt;dstenger&gt;        &lt;/xs:sequence&gt;  
(17:41) &lt;StephanR&gt;https://schemas.opengis.net/citygml/1.0/cityGMLBase.xsd  
(17:41) &lt;StephanR&gt;&lt;xs:import namespace="urn:oasis:names:tc:ciq:xsdschema:xAL:2.0" schemaLocation="http://docs.oasis-open.org/election/external/xAL.xsd"/&gt;  
(17:41) &lt;dstenger&gt;&lt;xs:schema xmlns="http://www.opengis.net/citygml/1.0" xmlns:xAL="urn:oasis:names:tc:ciq:xsdschema:xAL:2.0"  
(17:41) &lt;dstenger&gt;    xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:gml="http://www.opengis.net/gml"  
(17:41) &lt;dstenger&gt;    targetNamespace="http://www.opengis.net/citygml/1.0" elementFormDefault="qualified" attributeFormDefault="unqualified"&gt;  
(17:41) &lt;dstenger&gt;    &lt;xs:import namespace="http://www.opengis.net/gml" schemaLocation="http://schemas.opengis.net/gml/3.1.1/base/gml.xsd"/&gt;  
(17:41) &lt;dstenger&gt;    &lt;!-- Local Copy xs:import namespace="urn:oasis:names:tc:ciq:xsdschema:xAL:2.0" schemaLocation="../xAL/xAL.xsd"/ --&gt;  
(17:41) &lt;dstenger&gt;    &lt;xs:import namespace="urn:oasis:names:tc:ciq:xsdschema:xAL:2.0" schemaLocation="http://docs.oasis-open.org/election/external/xAL.xsd"/&gt;  
(17:54) &lt;dstenger&gt;https://github.com/mfalaize/schema-fetcher  
(18:01) &lt;StephanR&gt;for the old ogc-schemas only these urls are affected  
(18:01) &lt;StephanR&gt;"http://docs.oasis-open.org/election/external/xAL.xsd"  
(18:01) &lt;StephanR&gt;"http://docs.oasis-open.org/regrep/v3.0/schema/rim.xsd"  
(18:01) &lt;StephanR&gt;"http://schemas.wmo.int/metce/1.2/procedure.xsd"  
(18:01) - tfr42 quit (Ping timeout: 272 seconds)  
(18:04) &lt;StephanR&gt;rg "schemaLocation=" | cut -d"=" -f 2 | cut -d" " -f1 | grep "http" | grep -v "http://www.w3.org/" | grep -v "http://www.opengis.net" | grep -v "schemas.opengis.net" | sort -u  
(18:05) - dstenger quit (Quit: Client closed)  
(18:05) &lt;copierrj&gt;"http://docs.oasis-open.org/election/external/xAL.xsd"/&gt;  
(18:05) &lt;copierrj&gt;"http://docs.oasis-open.org/regrep/v3.0/schema/rim.xsd"  
(18:05) &lt;copierrj&gt;"http://schemas.wmo.int/metce/1.2/procedure.xsd"/&gt;  
(18:05) &lt;copierrj&gt;"https://schemas.isotc211.org/19139/-/gmd/1.0/gmd.xsd"/&gt;  
(18:13) - dstenger joined  
(18:14) &lt;copierrj&gt;https://github.com/deegree/deegree3/pull/1954  
(18:14) &lt;log-bot&gt;deegree3#1954 Set testParsingCityGML to ignore  
(18:14) &lt;log-bot&gt;deegree3#1954  dstenger wants to merge 1 commits (1 files) from deegree:fix/ignoreTestParsingCityGML-1953  
(18:14) &lt;dstenger&gt;+1  
(18:14) &lt;copierrj&gt;by merging this PR we could get unstuck asap  
(18:14) &lt;copierrj&gt;+1  
(18:15) &lt;StephanR&gt;+1 (to get unstuck)  
(18:17) &lt;copierrj&gt;merged  
(18:20) &lt;copierrj&gt;added message to GitHub issue  
(18:21) &lt;dstenger&gt;Status of reference implementations: Tests passed successfully and renewal was submitted.  
(18:21) &lt;copierrj&gt;🎉  
(18:22) &lt;copierrj&gt;Next meeting 27th of May?  
(18:22) &lt;copierrj&gt;17:00h-18:00h  
(18:23) &lt;StephanR&gt;+1  
(18:23) &lt;copierrj&gt;+1  
(18:23) &lt;dstenger&gt;+1  
