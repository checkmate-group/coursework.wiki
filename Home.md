# Welcome to the coursework wiki!

[Coursework Requirements](../tree/main/.git_assets/coursework_requirements.pdf)


## Project Style Guide
The codebase has a custom style guide which can be found within its dedicated page on the Wiki. It takes inspiration from the Google JS style guide which can be found [here](https://google.github.io/styleguide/jsguide.html).


## How to build and run the project first-time
1. `docker-compose up --build`

_Warning: Old command usage for deprecated version_
1. `docker build -t checkmate:1.0 .`
2. `docker run -p 5000:8080 [Image ID]`

## How to rebuild specific docker image only
1. `docker compose build <image name>`


## Travis CI
For unit testing we use [Travis CI](https://travis-ci.com)


## Branches
### Main
This branch is used for tracking the most recent commit. Every so often we merge the develop and main branches
so that main gets updated.

### Develop
Main development branch where commits are normally pushed to during the development of the project.

### Release
For each release/sprint, we merge the repository as-is to the release branch so that each commit represents 
a final release version of the project at that stage.
