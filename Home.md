# Welcome to the coursework wiki!

[Coursework Requirements](../tree/main/.git_assets/coursework_requirements.pdf)

# Style Guide
### Folder Names
`folder`
`example_folder_name`

## Code
### Function Names
<code>
function example_function_name() {
     return "Hello, World!;
}
</code>


## How To Run Docker
1. `docker-compose up --build`


_Only needed for v1.0.0 (Sprint 1)_
1. `docker build -t checkmate:1.0 .`
2. `docker run -p 5000:8080 [Image ID]`


## Branches
### Main
This branch is used for tracking the most recent commit. Every so often we merge the develop and main branches
so that main gets updated.

### Develop
Main development branch where commits are normally pushed to during the development of the project.

### Release
For each release/sprint, we merge the repository as-is to the release branch so that each commit represents 
a final release version of the project at that stage.
