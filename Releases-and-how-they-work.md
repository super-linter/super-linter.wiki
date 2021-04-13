# Github Super-Linter release and how it works

This is an interesting problem with more interesting code... We needed to be able to cut multiple releases from different avenues. 

## Deploying Latest
This method is done when code is pushed from a feature branch into the `master` branch.  
At this point, **GitHub Actions** is triggered and builds the codebase inside the `master` branch, and then uploads the following images:
- `docker://github/super-linter:latest`
- `gcr.io/github/super-linter:latest`

By uploading to **DockerHub** and **GitHub Container** registry we can make sure users have multiple options to help pull in the image locally and with the *best* connection speeds available.

## Deploying Release Versions
This is where things got interesting... When we want to deliver a release, we need the master branch to be in sync with the release version while published. What this means: We need to have the `action.yml` updated to the release version at the same time so that when pulled, they are the same, and users are receiving the version they believed they picked up, and not a version earlier... To achieve this, we need an interesting bit of automation.

### Release Workflow
The release workflow works as follows:
- An Admin for **GitHub/Super-Linter** creates an Issue for creating a Release
  - This is done with an Issue Template to help build the automation needed
- This event triggers a **GitHub Actions Workflow**
- The job does basic sanity to make sure correct actors and information are present
- Actions then update the issue that automation has been started and a Release is being crafted
- Actions starts a **GitHub Deployment** for the upcoming Release
- Actions log into the container registries needed
- Actions call a custom script to update the `action.yml` file with the new Release version, create a branch, create a Pull-Request, and push all back to the repository
- Actions then builds the container image with the updated code that will be deployed
  - This makes sure all versions are in sync for the Pull-Request
- Actions then pushes the newly created images to:
  - `docker://github/super-linter:latest`
  - `docker://github/super-linter:v3`
  - `docker://github/super-linter:${{ env.RELEASE_VERSION }}`
  - `ghcr.io/github/super-linter:latest`
  - `ghcr.io/github/super-linter:v3`
  - `ghcr.io/github/super-linter:${{ env.RELEASE_VERSION }}`
- At this point, Actions can now create the Release on the **GitHub/Super-linter** repository
- This in turn makes the actions available to end-users when calling:
  - `uses: github/super-linter`
- Actions the Closes the Pull-Request, and  updates the **GitHub Deployment**
