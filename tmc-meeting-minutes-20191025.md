# TMC Meeting Minutes 2019-10-25

```
(11:05:34)  <tfr42   > :  HI
(11:06:00)  <dstenger> :  Hi
(11:07:14)  <copierrj> :  hi
(11:07:55)  <dstenger> :  Hi
(11:09:02)  <copierrj> :  hangout?
(11:09:11)  <tfr42   > :  Yep. https://hangouts.google.com/call/L6ShS8HVj_sX4l09qTlRAEEI
(11:15:56)  <tfr42   > :  What's on our agenda for today?
(11:16:43)  <copierrj> :  status of inspire support
(11:17:45)  <tfr42   > :  Update of website to link PDF documentation instead of ZIP file with HTML files
(11:17:47)  <tfr42   > :  And then PR
(11:17:59)  <tfr42   > :  anything else?
(11:20:26)  <tfr42   > :  Pending release 3.4.10
(11:20:26)  <tfr42   > :  OK, let's start with the status INSPIRE support
(11:23:39)  <tfr42   > :  Main entry page at JRC https://inspire-geoportal.ec.europa.eu/
(11:23:39)  <tfr42   > :  Currently the workspaces for INSPIRE delivered with deegree release are out of date
(11:27:29)  <tfr42   > :  A maintained deegree-based INSPIRE service is hosted by the city of Hamburg https://geodienste.hamburg.de/HH_WFS_INSPIRE_Schutzgebiete?ACCEPTVERSIONS=2.0.0&REQUEST=GetCapabilit... based on deegree 3.4.x
(11:31:56)  <tfr42   > :  users should check which mapping to use, Blob has some advantages over the relational mapping
(11:33:10)  <tfr42   > :  So, in general it should be possible to set it up, but it requires some efforts in configuration
(11:34:59)  <tfr42   > :  and should pass the JRC ETF validator http://inspire-sandbox.jrc.ec.europa.eu/etf-webapp/
(11:40:51)  <tfr42   > :  Publishing the PDF documentation on the website
(11:40:52)  <tfr42   > :  current status is that all links have been changed
(11:40:54)  <tfr42   > :  https://www.deegree.org/documentation/
(11:45:43)  <tfr42   > :  HTML and PDF are published by a short script
(11:46:13)  <tfr42   > :  what is missing is the execution of the script by jenkins job
(11:47:13)  <tfr42   > :  The new PDF has a different style
(11:47:53)  <tfr42   > :  current SNAPSHOT http://buildserver.deegree.org/job/deegree-3.4-master/ws/deegree-services/deegree-webservices-handbo...
(11:48:48)  <copierrj> :  looks fine by me
(11:49:08)  <tfr42   > :  Finally some OPEN PR
(11:51:40)  <tfr42   > :  https://github.com/deegree/deegree3/pull/995
(11:53:06)  <tfr42   > :  This PR has been tested locally with GdalLayer and GdalTileStore with gdal 2.4.0 library installed
(11:58:18)  <copierrj> :  +1
(11:58:21)  <tfr42   > :  +1
(11:59:17)  <dstenger> :  +1
(11:59:47)  <dstenger> :  Please update the handbook as well.
(11:59:43)  <tfr42   > :  OK
(11:59:53)  <copierrj> :  merged
(12:00:15)  <tfr42   > :  Regarding the travis-ci issues which are blocking us we 've got this issue http://buildserver.deegree.org/view/misc/job/deegree%20PR/
(12:00:45)  <tfr42   > :  https://github.com/deegree/deegree3/issues/651
(12:01:50)  <copierrj> :  my suggestion: configure jenkins, drop travis
(12:01:54)  <tfr42   > :  +1
(12:02:13)  <dstenger> :  0
(12:02:34)  <tfr42   > :  may be the last PR for today https://github.com/deegree/deegree3/pull/1000/ , it was number #1000 !!!
(12:03:54)  <copierrj> :  +1
(12:03:54)  <dstenger> :  +1
(12:03:58)  <tfr42   > :  +1
(12:04:24)  <copierrj> :  merged
(12:04:34)  <copierrj> :  next meeting PR only?
(12:04:49)  <tfr42   > :  yep!
(12:04:56)  <tfr42   > :  Next meeting is 8th of Nov same time
(12:04:59)  <dstenger> :  +1
(12:05:06)  <tfr42   > :  Shall we make a release
(12:05:17)  <copierrj> :  +1
(12:05:29)  <dstenger> :  +1
(12:05:36)  <tfr42   > :  +1
(12:05:46)  <tfr42   > :  Ok, 3.4.10 release will be prepared
(12:06:07)  <copierrj> :  bye
```