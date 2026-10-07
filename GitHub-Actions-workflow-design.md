This document explains how we designed GitHub Actions workflows in the project, including decisions made and conventions to keep them clean and maintable.

# Core Workflow

## Maven Build

At this stage, we take the source code and build it into artifacts (JAR files, custom, etc.). Then, the artifacts will be uploaded to an remote artifactory (JFrog or GitHub Packages).

- Input: source code
- Processing steps:
- Output: 

## Docker Build Push

- Input: source code, build artifacts (build images from JAR files, from workflow or artifactory?)

## Versioning

## Trigger Release

# Development Scenarios

