## Run Jenkins jobs

NOTE: In order to avoid rollbacks, it's a good idea to run the 3.3/3.4 jobs as normal (non-release) jobs first and only to go on if these builds succeeds.

 * 3.3: [Link](http://buildserver.deegree.org/job/deegree-3.3-master/) -> "Perform Maven Release"
 * 3.4: [Link](http://buildserver.deegree.org/job/deegree-3.4-master/) -> "Perform Maven Release"
 * Schema Upload (3.4): [Link](http://buildserver.deegree.org/job/deegree-3.4-upload-schemas/) -> "Build Now"

## Publish the handbook
Login to plaza.deegree.org (ssh), then:

```
cd /var/www/download.deegree.org/documentation/
./getDocsForReleaseVersion.sh 3.3.11
sudo su
chown -R www-data:www-data 3.3.11
```
NOTE: You need to exchange 3.3.11 with the correct version.

## Update homepage
 * Login to Drupal: http://www.deegree.org/?q=user
 * Update Download page: http://www.deegree.org/Download
 * Update Documentation page: http://www.deegree.org/Documentation
 * Update News block: http://www.deegree.org/Documentation#overlay=admin/structure/block/manage/block/1/configure%3Fdestination%3Dnode/3

## Update tmc-meeting page

http://wiki.deegree.org/deegreeWiki/TmcMeeting

Hints:
 * Use former meeting pages as template
 * Don't forget to attach the IRC log.

## Update GitHub pull requests

TODO: Torsten, please describe what to do.

## Send release announcement

Subject (adapt versions!): deegree webservices 3.3.11 and 3.4-pre13 available

Text (adapt versions and links!):
```
Dear deegree users,

we're happy to be able to announce new official deegree-webservices releases:

* New point release: 3.3.X *

- Download: http://www.deegree.org/Download
- Documentation: http://www.deegree.org/Documentation
- Changelog: https://github.com/deegree/deegree3/issues?milestone=X&state=closed

* New development release: 3.4-X *

- Download: http://repo.deegree.org/content/repositories/public/org/deegree/deegree-webservices/3.4-X
- Changelog: See TMC meeting minutes

* Meeting minutes from TMC meeting/pull session *

http://wiki.deegree.org/deegreeWiki/TmcMeeting/TmcMeetingX

Enjoy!

```
