This document explains how we designed GitHub Actions workflows in the project, including decisions made and conventions to keep them clean and maintable.

# Core Workflow







## Maven Build

At this stage, we take the source code and build it into artifacts (JAR files, custom, etc.). Then, the artifacts will be uploaded to an remote artifactory (JFrog or GitHub Packages).

- Input: source code
- Processing steps:
- Output: 

## Docker Build Push

- Input: source code, build artifacts (build images from JAR files)

**Note:** build artifacts from workflow are supposed to be used, not the ones pulled from artifactories. This is because there is an edge case that we need to verify if Docker build is successful or not, but do not push any artifacts or Docker images.

## Versioning

The current version you see (in main branch or any branch) is always SNAPSHOT and NOT-RELEASED. It's the next MINOR/PATCH version compared to the last released version.

Any PR can either keep the version unchanged (so it will use automatic versioning, next release is minor/patch bump), or override the version (manually control the version, with SNAPSHOT or NOT is both okay, so that custom version will be used to release if the PR is merged).

> Why default bumping is minor version? That's because we want to leave space for hotfixes targeting to that specific version in the future. So in that case, we will bump to the next patch version. So consumer can stick to the format x.y.* version to keep them updated with latest fixes without any new  changes introduced.

> Also, I've seen many projects just bump their project patch for PR merges, and most of them will never hit 1.0.0 :)

## Trigger Release

# Development Scenarios

## Quality check for commits pushed

## Deploy a feature branch

## Release a new version

## Deploy hotfixes

> Generally, we should apply hotfixes to older versions for library only.

---

Considerations for Build Once Deploy Anywhere:

- JAR file: contains project version in `pom.xml`, `pom.properties`, and `MANIFEST.MF`
- Docker image: built from extracted JAR file, likely to contains project version as well

So when building the JAR file, we can keep a signal that indicates the artifact is temporary. For Maven, it's the `-SNAPSHOT` suffix. But from which commit artifact is undetermined:

- backoffice-service-1.0.2-SNAPSHOT.jar (snapshot)
- backoffice-service:1.0.2-SNAPSHOT (snapshot)
- backoffice-service-1.0.2.jar (release)
- backoffice-service:1.0.2 (release)

However, having a short commit SHA for builds is useful. But we only append the commit SHA to the artifacts AFTER it's built. Timestamp is sometimes useful too. This can be done by create another tag for the base image (Docker) or rename before pushed to artifactory (JFrog):

- backoffice-service-1.0.2-SNAPSHOT (snapshot, available in CI workflow)
- backoffice-service:1.0.2-SNAPSHOT (snapshot, available in CI workflow)
- backoffice-service-1.0.2-SNAPSHOT-1234abc (snapshot, published in artifactory)
- backoffice-service:1.0.2-SNAPSHOT-1234abc (snapshot, published in container registry)

> I think it would be better to only build the snapshot-commit artifacts only, so people won't get confused about how and when to use each of the two versions.

> We can leverage the option `finalName` in `pom.xml` to append the commit SHA suffix. This option defaults to `${artifactId}-${version}`, so we would like to change it to `${artifactId}-${version}${suffix}` (suffix can be either env var or a property).

https://12factor.net/build-release-run

Deployment should happen for tag pushes against an environment (dev, nonprod, prod) or automatically triggered by deploy branch. Do not take deploy for CI internal artifacts (unpublished without commit SHA):

- Flow tag pushes: get tag name -> version -> deploy to all envs (default, sequentially or in parallel)
- Flow tag redeploy: inputs (select 1 tag, 1 environment) -> get tag name -> version -> deploy to that single environment
- Flow trigger: inputs (1 version string, 1 environment) -> that version -> deploy to that single environment