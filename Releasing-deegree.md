## Checklist

Tasks do be done when publishing a release version of deegree: 

- [ ] create new milestone on github https://github.com/deegree/deegree3/milestones/ 
- [ ] tag and label all merged PR for this milestone, use a query like [is:pr is:merged merged:>=2022-03-02](https://github.com/deegree/deegree3/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2022-03-02+). Follow also [Update GitHub pull requests](#update-github-pull-requests)
- [ ] [run build job](#Run-Jenkins-jobs) **without perform release enabled** 
- [ ] _**Continue when no error occurred!**_
- [ ] [run build job](#run-jenkins-jobs) **with maven release perform enabled**
- [ ] verify that relevant artifacts have been uploaded to nexus: https://repo.deegree.org/repository/public/org/deegree/deegree-webservices/
- [ ] update Dockerfile to new version: https://github.com/deegree/deegree3-docker/blob/master/Dockerfile
- [ ] build docker image from Dockerfile
- [ ] locally test docker image as described in https://github.com/deegree/deegree3-docker/blob/master/README.md
- [ ] _**Continue when no fatal or unknown error occurred!**_
- [ ] create docker tag: https://github.com/deegree/deegree3-docker/tags
- [ ] push docker image to: https://hub.docker.com/r/deegree/deegree3-docker/
- [ ] create release from tag: https://github.com/deegree/deegree3-docker/releases
- [ ] publish documentation as described [here](#Publish-the-handbook) 
- [ ] create release from tag and upload [WAR](https://repo.deegree.org/#browse/search/maven=attributes.maven2.artifactId%3Ddeegree-webservices%20AND%20version%3D3.5.*%20AND%20assets.attributes.maven2.extension%3Dwar) and [PDF](https://repo.deegree.org/#browse/search/maven=attributes.maven2.artifactId%3Ddeegree-webservices-handbook%20AND%20version%3D3.5.*%20AND%20assets.attributes.maven2.extension%3Dzip) artifacts to https://github.com/deegree/deegree3/releases 
- [ ] publish tag and use "auto-generate release notes" 
- [ ] close milestone and add link to release tag
- [ ] update and publish website as described [here](#update-homepage)
- [ ] update end-of-life matrix: https://github.com/deegree/deegree3/wiki/End-of-Life-and-Support-Matrix
- [ ] send email out to mailing lists as described [here](#Send-release-announcement)
- [ ] Send a tweet for #deegree_org at twitter: https://twitter.com/deegree_org

## Update GitHub pull requests

Tag every merged pull request with ["bug"](https://github.com/deegree/deegree3/pulls?q=is%3Apr+is%3Amerged+label%3Abug), ["enhancement"](https://github.com/deegree/deegree3/pulls?q=is%3Apr+is%3Amerged+label%3Aenhancement) or ["feature"](https://github.com/deegree/deegree3/pulls?q=is%3Apr+is%3Amerged+label%3Afeature). Remove other tags such as ["in progress"](https://github.com/deegree/deegree3/pulls?q=is%3Apr+is%3Amerged+label%3A%22in+progress%22) or ["under review"](https://github.com/deegree/deegree3/pulls?q=is%3Apr+is%3Amerged+label%3A%22under+review%22+) and assign it to the target milestone. For PR which have been rejected by TMC add flag ["invalid"](https://github.com/deegree/deegree3/pulls?q=is%3Apr+is%3Amerged+label%3A%22invalid%22+), "duplicate" or "wontfix" remove any milestone set.
Comment on rejected pull request as described in [pull request response templates](Pull-request-response-templates).

## Run Jenkins jobs

NOTE: You need to be logged in to Jenkins, otherwise the relevant actions are not available.

In order to avoid the need for manual rollbacks, always run the jobs as normal (non-release) jobs first and only to go on if these builds succeed:

 * 3.4: [Link](https://buildserver.deegree.org/view/All/job/deegree-3.4/job/deegree-3.4-release-pipeline/) -> "Build with parameters" **without** release perform
 * 3.5: [Link](https://buildserver.deegree.org/view/All//job/deegree-3.5-release-pipeline/) -> "Build with parameters" **without** release perform

If build worked fine, perform the actual release:

 * 3.4: [Link](https://buildserver.deegree.org/view/All/job/deegree-3.4/job/deegree-3.4-release-pipeline/) -> "Build with parameters" **and** release perform enabled
 * 3.5 [Link](https://buildserver.deegree.org/view/All//job/deegree-3.5-release-pipeline/) -> "Build with parameters" **and** release perform enabled

### Cleaning up in case the release perform failed

_Attention_: If a release build fails, clean up Jenkins before continuing:

 * Log in to central.deegree.org via SSH. Become hudson: `sudo su - hudson`
 * Change to checkout directory: `cd /home/hudson/hudson-builds/{Jenkins Job}/workspace`
 * Check status: `git status`
 * Remove untracked files: `git clean -fd`
 * Revert changes: `git reset --hard master` (if commits have been made by release plugin, reset to specific commit)
 * Remove tag if necessary: `git tag -d {Release tag}`
 * Remove remote tag if necessary: `git push origin/master :refs/tags/{Release tag}`

## Publish the handbook

Run build job: https://buildserver.deegree.org/view/misc/job/internal/job/publish-documentation
with parameter RELEASE_VERSION=`3.4.X` 

_WORKAROUND:_
Login to central.deegree.org (ssh), then:
```
cd /var/www/download.deegree.org/documentation/
rm current
ln -s ./3.4.X ./current
```

NOTE: You need to exchange 3.4.X with the correct version.

## Update homepage
 * Clone the website https://github.com/deegree/deegree.github.io.git
 * Update the main page: `pages/pages-root-folder/index.md` -> https://www.deegree.org/  
 * Update Download page: `pages/download.md` -> https://www.deegree.org/download  
 * Update Documentation page: `pages/documentation.md` -> https://www.deegree.org/documentation  
 
## Send release announcement

NOTE: adapt versions and links!
```
Subject: deegree webservices 3.4.X available
```
Body: 
```
Dear deegree users,

we're happy to be able to announce new official deegree-webservices releases:

* New point release: 3.4.X *

- Download: http://www.deegree.org/Download
- Documentation: http://www.deegree.org/Documentation
- Changelog: https://github.com/deegree/deegree3/issues?milestone=X&state=closed

Enjoy!
```