## Run the release job (buildserver.deegree.org)
 * Prerequisits:
  * You need a hudson account
 * Steps:
  * TODO

## Publish the handbook

Login to plaza.deegree.org (ssh), then:

```
cd /var/www/download.deegree.org/documentation/
./getDocsForReleaseVersion.sh 3.3.11
sudo su
chown -R www-data:www-data 3.3.11
```
NOTE: You need to exchange 3.3.11 with the correct version.

## Update www.deegree.org

 * Login to Drupal: http://www.deegree.org/?q=user
 * Update Download page: http://www.deegree.org/Download
 * Update Documentation page: http://www.deegree.org/Documentation
 * Update News block: http://www.deegree.org/Documentation#overlay=admin/structure/block/manage/block/1/configure%3Fdestination%3Dnode/3

## Prepare tmc-meeting page (wiki)
 * Prerequisits:
  * You need a wiki account
 * Steps:
  * TODO

## Send release announcement to mailing list (email)
 * Prerequisits:
  * You need a email client
 * Steps:
  * TODO
