## Run the release job (buildserver.deegree.org)
 * Prerequisits:
  * You need a hudson account
 * Steps:
  * TODO

## Publish the handbook on download.deegree.org

Login to plaza.deegree.org (ssh), then:

```
cd /var/www/download.deegree.org/documentation/
./getDocsForReleaseVersion.sh 3.3.11
sudo su
chown -R www-data:www-data 3.3.11
```
NOTE: You need to exchange 3.3.11 with the correct version.

## Update deegree.org (drupal)
 * Prerequisits:
  * You need a drupal account
 * Steps:
  *  TODO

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
