Our CI Pipeline is hosted on [Travis](https://travis-ci.com/AmyAssist).
Travis is a continuous integration platform and offers free CI for Open Source projects.

[What is a CI Pipeline?](https://docs.travis-ci.com/user/for-beginners/#what-is-continuous-integration-ci)

## Travis Setup
Travis is configured with `.travis.yml`, the [configuration file](https://github.com/AmyAssist/Amy/blob/dev/.travis.yml) is in the GitHub repository.
We use the [GitHub integration](https://github.com/marketplace/travis-ci) of Travis to trigger the Pipeline for **pushes**, **Pull Requests** and **tags**.

## Pipeline
There are 4 different Pipelines [Release](#Release), [dev](#dev), [Pull Request](#Pull-Request) and [default](#Default).
This Pipelines gets triggert on different events in GitHub.

### Release
**Trigger**: git tag(starting with `v`) on the `master` branch

**stage**: deploy

**Description**:
The Release Pipeline runs for a new releases of Amy(new version, not `-SNAPSHOT`).
It is triggert by tagging the commit with the new version, e.g. `git tag v1.0.0`.
The Pipeline is will then build the hole project and deploy it to maven.
Also the fat jars of the master node and the plugins are uploaded to a [GitHub Release](https://github.com/AmyAssist/Amy/releases).

### Dev
**Trigger**: git push(merging of PR) on the `dev` branch

**stage**: dev deploy

**Description**:
Deploy the license information to [github-pages](https://amyassist.github.io/Amy).
Deploy the current snapshot version to [oss.sonatype.org](https://oss.sonatype.org/content/repositories/snapshots/io/github/amyassist/).
Build and deploy the docker image to [Docker Hub](https://hub.docker.com/r/amyassist/amy/).

### Pull Request
**Trigger**: git push on branch with open Pull Request in `dev`

**stage**: test and code quality

**Description**:
Runs the Systemtests and shows the result in the Pull Request.
A Pull Request can only be merged if all tests pass.

### Default
**Trigger**: git push on any branch

**stage**: test and code quality

**Description**:
Builds the project and runs the JUnit tests with coverage.
Sonarcloud analyzes the code and create a report which is deployed to [sonarcloud.io](https://sonarcloud.io/dashboard?id=io.github.amyassist%3Aamy).
If there is a open Pull Request sonarcloud also reports the result to it.