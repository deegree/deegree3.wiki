# TMC Meeting Minutes 2019-04-05

(11:00) - Sie sind nun in #deegree  
(11:00) - Topic: Welcome to deegree, an OSGeo project. Visit the main project page at http://deegree.org and our wiki at http://wiki.deegree.org with lots of extra info. Check out a running system at http://demo.deegree.org and follow us on twitter @deegree_org.  
(11:00) - Das Topic wurde von jmays am 10.11.2010 um 16:03:31 Uhr gesetzt  
(11:00) &lt;StephanR&gt;Hi  
(11:02) &lt;tfr42&gt;Hi  
(11:02) - copierrj joined  
(11:02) &lt;copierrj&gt;hi  
(11:02) &lt;StephanR&gt;Hi  
(11:02) &lt;tfr42&gt;https://hangouts.google.com/call/uemZak-SiAiVu-pA0WrxAEEI  
(11:03) &lt;tfr42&gt;Hello everybody  
(11:04) &lt;tfr42&gt;What is on our agenda for today?  
(11:04) &lt;StephanR&gt;Website: https://github.com/deegree/deegree3/issues/967  
(11:05) &lt;tfr42&gt;Release 3.4.5  
(11:05) &lt;tfr42&gt;FOSS4G talk in Bucharest  
(11:09) &lt;tfr42&gt;If time remains then review open pull requests  
(11:10) &lt;tfr42&gt;OK  
(11:10) &lt;tfr42&gt;Then let's start with topic website  
(11:21) &lt;StephanR&gt;for the dns update it is required to set a CNAME from deegree.org to deegree.github.io and also add a CNAME from www.deegree.org to deegree.github.io  
(11:23) &lt;tfr42&gt;this was the old issue https://trac.osgeo.org/osgeo/ticket/2006  
(11:24) &lt;StephanR&gt;maybe we cold add following code-block  
(11:24) &lt;StephanR&gt;@                        IN CNAME          http://deegree.github.io  
(11:24) &lt;StephanR&gt;www                      IN CNAME          http://deegree.github.io  
(11:25) &lt;StephanR&gt;the correct code block:  
(11:25) &lt;StephanR&gt;@                        IN CNAME          deegree.github.io  
(11:25) &lt;StephanR&gt;www                      IN CNAME          deegree.github.io  
(11:25) &lt;StephanR&gt;the correct code-block:  
(11:25) &lt;StephanR&gt;@                        IN CNAME          deegree.github.io.  
(11:25) &lt;StephanR&gt;www                      IN CNAME          deegree.github.io.  
(11:35) &lt;tfr42&gt;Ticket created https://trac.osgeo.org/osgeo/ticket/2272#ticket  
(11:45) &lt;tfr42&gt;Release 3.4.5  
(11:45) &lt;tfr42&gt;it has been published to all websites and mailing lists  
(11:48) &lt;tfr42&gt;new issue has been reported that WFS-T INSERT action take far longer than with release version 3.4.3  
(11:48) &lt;tfr42&gt;I will add an issue later to github  
(11:50) &lt;tfr42&gt;Slides for the Talk at the FOSS4G 2019 in Bucharest are on google drive  
(11:50) &lt;tfr42&gt;link should be out by email  
(11:52) &lt;tfr42&gt;Now PR :  
(11:52) &lt;tfr42&gt;https://github.com/deegree/deegree3/pull/949  
(11:59) &lt;copierrj&gt;st_asewkt(geometry)  
(12:00) &lt;tfr42&gt;Ok, added this to PR #949 : https://github.com/deegree/deegree3/pull/949#issuecomment-480219179  
(12:01) &lt;copierrj&gt;next meeting 26th of April?  
(12:01) &lt;StephanR&gt;+1 (11:00-12:00)  
(12:01) &lt;tfr42&gt;+1  
(12:01) &lt;copierrj&gt;+1  
(12:02) - copierrj quit (Quit: Page closed)  
(12:03) &lt;tfr42&gt;byew  
(12:03) &lt;StephanR&gt;bye  
