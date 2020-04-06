# TMC Meeting Minutes 2020-04-03

(11:09) &lt;tfr42&gt;What is on our agenda for today?  
(11:09) &lt;copierrj&gt;https://hangouts.google.com/call/PaUqxXCTvjrjzzbH8a72AEEI  
(11:09) &lt;tfr42&gt;Current status of the CI  
(11:09) &lt;StephanR&gt;FYI, i will only record the chatlog for today  
(11:09) &lt;tfr42&gt;Ok, thanks  
(11:10) &lt;tfr42&gt;status of the relase 3.4.12  
(11:10) &lt;tfr42&gt;Open pull requests  
(11:11) &lt;tfr42&gt;anything else?  
(11:11) &lt;tfr42&gt;if not, let's start  
(11:11) &lt;tfr42&gt;First topic - CI  
(11:12) &lt;tfr42&gt;https://github.com/deegree/deegree3/issues/1049  
(11:13) &lt;tfr42&gt;Current status of the open pull request: http://buildserver.deegree.org/view/All/job/deegree-3.4/job/pull-request/view/change-requests/  
(11:15) &lt;tfr42&gt;We will disable Travis CI  
(11:15) &lt;copierrj&gt;+1  
(11:15) &lt;tfr42&gt;+1  
(11:18) - nikk joined  
(11:19) - nikk hat sich zu Guest58735 umbenannt  
(11:19) - Guest58735 quit (Remote host closed the connection)  
(11:24) &lt;tfr42&gt;http://buildserver.deegree.org/view/All/job/deegree-3.4/job/pull-request/job/PR-1053/  
(11:25) &lt;copierrj&gt;https://hangouts.google.com/call/PaUqxXCTvjrjzzbH8a72AEEI  
(11:26) &lt;copierrj&gt;http://buildserver.deegree.org/blue/organizations/jenkins/pipelines  
(11:31) &lt;copierrj&gt;https://github.com/deegree/deegree3/settings/hooks  
(11:34) &lt;tfr42&gt;I made a comment to https://github.com/deegree/deegree3/issues/1049  
(11:35) &lt;tfr42&gt;moved to new issue https://github.com/deegree/deegree3/issues/1054  
(11:36) &lt;tfr42&gt;that's it about CI  
(11:37) &lt;tfr42&gt;http://buildserver.deegree.org/view/All/job/deegree-3.4/job/pull-request/view/change-requests/  
(11:38) &lt;tfr42&gt;http://buildserver.deegree.org/view/All/job/deegree-3.4/job/pull-request/view/change-requests/job/PR-1048/  
(11:45) - tfr42 quit (Remote host closed the connection)  
(11:51) - tfr42 joined  
(11:51) &lt;tfr42&gt;http://buildserver.deegree.org//view/All/job/deegree-3.4/job/pull-request/view/change-requests/job/PR-1053/1//testReport/junit/org.deegree.services.wfs/WFSCite100IntegrationTest/Integration_Test___initializationError/  
(11:54) &lt;copierrj&gt;java.io.FileNotFoundException: /tmp/~2Fhome~2Fhudson~2Fhudson-home~2Fjobs~2Fdeegree-3.4~2Fjobs~2Fpull-request~2Fbranches~2FPR-1053~2Fworkspace~2Fdeegree-tests~2Fdeegree-compliance-tests~2Ftarget~2Ftest-classes~2Fcom~2Foccamlab~2Fte~2Fscripts/functions/index.xml (No such file or directory)at java.io.FileInputStream.open0(Native Method)at  
(11:54) &lt;copierrj&gt;java.io.FileInputStream.open(FileInputStream.java:195)at java.io.FileInputStream.&lt;init&gt;(FileInputStream.java:138)at java.io.FileInputStream.&lt;init&gt;(FileInputStream.java:93)at sun.net.www.protocol.file.FileURLConnection.connect(FileURLConnection.java:90)at sun.net.www.protocol.file.FileURLConnection.getInputStream(FileURLConnection.java:188)at  
(11:54) &lt;copierrj&gt;org.apache.xerces.impl.XMLEntityManager.setupCurrentEntity(Unknown Source)at org.apache.xerces.impl.XMLVersionDetector.determineDocVersion(Unknown Source)at org.apache.xerces.parsers.XML11Configuration.parse(Unknown Source)at org.apache.xerces.parsers.XML11Configuration.parse(Unknown Source)at org.apache.xerces.parsers.XMLParser.parse(Unknown  
(11:54) &lt;copierrj&gt;Source)at org.apache.xerces.parsers.DOMParser.parse(Unknown Source)at org.apache.xerces.jaxp.DocumentBuilderImpl.parse(Unknown Source)at javax.xml.parsers.DocumentBuilder.parse(DocumentBuilder.java:205)at com.occamlab.te.index.Index.&lt;init&gt;(Index.java:63)at com.occamlab.te.Generator.generateXsl(Generator.java:157)at  
(11:54) &lt;copierrj&gt;com.occamlab.te.Test.main(Test.java:212)at org.deegree.services.CiteWrapper.execute(CiteWrapper.java:70)at org.deegree.services.wfs.WFSCite100IntegrationTest.getResultSnippets(WFSCite100IntegrationTest.java:83)at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)at  
(11:54) &lt;copierrj&gt;sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)at java.lang.reflect.Method.invoke(Method.java:498)at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:50)at  
(11:54) &lt;copierrj&gt;org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:47)at org.junit.runners.Parameterized.allParameters(Parameterized.java:280)at org.junit.runners.Parameterized.&lt;init&gt;(Parameterized.java:248)at  
(11:54) &lt;copierrj&gt;sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)at java.lang.reflect.Constructor.newInstance(Constructor.java:423)at  
(11:54) &lt;copierrj&gt;org.junit.internal.builders.AnnotatedBuilder.buildRunner(AnnotatedBuilder.java:104)at org.junit.internal.builders.AnnotatedBuilder.runnerForClass(AnnotatedBuilder.java:86)at org.junit.runners.model.RunnerBuilder.safeRunnerForClass(RunnerBuilder.java:59)at  
(11:54) &lt;copierrj&gt;org.junit.internal.builders.AllDefaultPossibilitiesBuilder.runnerForClass(AllDefaultPossibilitiesBuilder.java:26)at org.junit.runners.model.RunnerBuilder.safeRunnerForClass(RunnerBuilder.java:59)at org.junit.internal.requests.ClassRequest.getRunner(ClassRequest.java:33)at  
(11:54) &lt;copierrj&gt;org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:362)at org.apache.maven.surefire.junit4.JUnit4Provider.executeWithRerun(JUnit4Provider.java:273)at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:238)at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:159)at  
(11:54) &lt;copierrj&gt;org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:384)at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:345)at org.apache.maven.surefire.booter.ForkedBooter.execute(ForkedBooter.java:126)at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:418)\  
(11:56) &lt;stenger&gt;https://github.com/opengeospatial/teamengine/tree/master/teamengine-core/src/main/java/com/occamlab/te  
(11:57) &lt;tfr42&gt;Short discussion about the release 3.4.12 available  
(11:57) &lt;tfr42&gt;https://github.com/deegree/deegree3/releases/tag/deegree-3.4.12  
(11:58) &lt;tfr42&gt;The testing was running using the docker image  
(11:58) &lt;tfr42&gt;docker run --name dg34 -p 8088:8080 -v ~/.deegree:/root/.deegree --rm deegree/deegree3-docker:v3.4.12  
(11:59) &lt;tfr42&gt;Using Utah Workspace WFS and WMS have been tests using QGIS  
(12:00) &lt;tfr42&gt;I would call it a smoke test and this was sucessful  
(12:00) &lt;tfr42&gt;shall we release 3.4.12 to public?  
(12:00) &lt;copierrj&gt;+1  
(12:00) &lt;tfr42&gt;+1  
(12:01) &lt;stenger&gt;+1  
(12:01) &lt;copierrj&gt;next tmc meeting 17th of April?  
(12:01) &lt;stenger&gt;+1  
(12:02) &lt;copierrj&gt;11:00h-12:00h?  
(12:03) &lt;copierrj&gt;Next infra meeting: 9th of April 17:00h?  
(12:03) &lt;stenger&gt;+1  
(12:03) &lt;tfr42&gt;+1  
