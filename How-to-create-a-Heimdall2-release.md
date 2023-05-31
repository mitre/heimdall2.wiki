## Creating a Release

1. Make sure your local Heimdall repo is up-to-date.
    1. Ensure you have the most recent commits to Heimdall with `git pull`. 
    2. Run `yarn install`. Note that this may take a while and could require you to fix broken dependencies. If you have a yarn.lock file in your repo already, you can delete it before doing the `yarn install`.
    3. Make a new commit in `frontend`, if there hasn't been one already since the last release. At the moment, we need a commit in the Heimdall frontend directory so that Heimdall-lite has a version bump.  The reason is that if its release version number doesn't match with the monorepo's as a whole, then it creates a massive 'Heimdall is out of date' banner for no reason. Therefore, if there is no new commit in the Heimdall frontend, make a change to a file in a file within `apps/frontend`. For example, add a real or trivial change to a markdown file, or so on. 
     - *Note: When running the `lerna` command in step 3, you will see what will be released. If the frontend (`@mitre/heimdall-lite`) is not one of those items, return to the instructions above (step 1.3).*
2. Update the files `VERSION` (with the new version number) and `CHANGELOG` (just copy paste from the draft release markdown); make sure to commit and push the changes. You can commit directly to master.
   - Note that at the moment, we have some very brittle, version-checking that occurs in HDF-Converters' ASFF mapper, so we can only do patch version increments (i.e. out of vX.Y.Z, you can only change Z).
   - Note: There might not be a draft release until a human-origin commit has been merged (i.e. the dependabot PRs being merged will not trigger the draft release workflow)
3. Create a release tag with `npx lerna version v2.x.x`
   - Note that we want to be very wary of doing a major version increment - please discuss internally before doing so.
   - Note: Heimdall uses Dependabot to keep dependencies up-to-date. Dependabot usually has a large number of PRs open, all of which will try to update when a push is made to the master branch. In order to complete the actions which are actually part of the release process, you might need to cancel the Dependabot PRs. ([SEE BELOW](#cancelling-workflow-runs))
   - The results from the lerna command should like something like below. If `@mitre/heimdall-lite` is not shown, go back to step 1.
```sh
lerna notice cli v5.6.2
lerna info current version 2.6.47
lerna info Looking for changed packages since v2.6.47

Changes:
 - @mitre/heimdall-lite: 2.6.47 => 2.6.48
```
4. Verify that the container builds successfully ([SEE BELOW](#verifying-heimdall-builds-correctly))
   - Note: make sure to actually run the container - don't assume that successfully building it is sufficient
5. Associate the [release](https://github.com/mitre/heimdall2/releases) with the tag created by Lerna.
   - Remove "## New Features" header if it's there
   - Add "## What's New" in the description if there's anything besides dependabot PRs
   - There is a dropdown on the draft release page that is used to do this. At first, it will be populated with the string `untagged` followed by a long hash. Click the dropdown, delete the existing tag string and pick the correct version from the list that should appear.

<img width="709" alt="Screen Shot 2023-01-03 at 4 01 02 PM" src="https://user-images.githubusercontent.com/57142072/210441752-b352373c-83bb-4f3f-a5dc-2c5d8b10bbb9.png">


6. Verify that [mitre-heimdall-staging](https://mitre-heimdall-staging.herokuapp.com/) works correctly by following the steps below.
  - Go to Heroku directly for deployment of Heimdall staging environment cause sometimes it take a while to automatically push out a new deployment.  
    - To manually deploy on Heroku:
      - Click on drop down menu then "Deploy a branch..."![Heroku Deploy](https://user-images.githubusercontent.com/112198118/211410566-efe52643-97c0-40fb-8852-c0d306a3d3fe.png)
      - Make sure that master is selected
      - You may be prompted by GitHub to login
  - Verification tests include:
    - Uploading an Evaluation and Profile
    - Compare View
    - Filtering
    - Database Storage 
    - OAuth Login
    - Results Table / Marking Results as Viewed
    - Exports
7. Promote `mitre-heimdall-staging` to production in [Heroku](https://dashboard.heroku.com/teams/mitre-saf/apps)
   - Not all users will have the proper authorization, so you might receive an error
8. Click `Publish Release`
  - Note: You may need to cancel extraneous workflows again. ([SEE BELOW](#cancelling-workflow-runs))

![Publish Release Button](https://github.com/mitre/docs-mitre-inspec/blob/master/images/Publish%20Button.png?raw=true)

9. Validate heimdall-lite.mitre.org works

10. Most probably, you'll also need to update and [release](https://github.com/mitre/saf/wiki/Creating-a-Release-of-the-SAF-CLI) the SAF CLI as well

The npm workflows will need to finish before moving forward with the SAF-CLI release. Reviewing the [Push-To-NPM](https://github.com/mitre/heimdall2/actions/workflows/push-to-npm.yml) Action to validate completion.  
_Note: This action may fail if HDF-Converters and/or InspectJS does not have a version update. Refer to the results of the `lerna` command previously ran_

## Verifying Heimdall Builds Correctly

#### Push to Docker Hub
Verify the containers push successfully to Docker Hub by viewing the CI status of the commit generated by Lerna (may require clearing cache or running incognito)
![Build Status Indicators](https://raw.githubusercontent.com/mitre/docs-mitre-inspec/master/images/Verify%20Heimdall%20Docker%20Hub%20Build%20Passes.png)

#### Run the Newest Release of Heimdall Locally

1. Make sure you have an existing Heimdall deployment with Docker Compose
2. Ensure you have setup your docker secrets with `./setup-docker-env.sh`
3. Build (or pull) the image.
  - If you want to build the image locally for testing, edit your `docker-compose.yml` and change `image: mitre/heimdall2:release-latest` to `build: .`
  - If you want to grab the latest version of Heimdall from DockerHub, edit your `docker-compose.yml` and change `image: mitre/heimdall2:release-latest` to `image: mitre/heimdall2:latest`. Note that the `latest` tag for Heimdall in DockerHub reflects the current state of the master branch (make sure the action that updates DockerHub has finished running before you try to pull this image), while `release-latest` reflects the last tagged release.
  - Run `docker compose pull` to ensure you have the latest container images specified in your `docker-compose.yml`; if you are building the Heimdall image locally, make sure to run `docker compose build`.
4. Remove any existing database content: `rm -rf data/`
5. Ensure the container starts successfully. Run `docker compose up`. You should be able to access Heimdall in your browser at `https://localhost:443` (note that you will get a self-signed certificate warning from your browser if you did not provide your own; this is not a problem for testing purposes).

## Cancelling workflow runs

Dependabot's PRs are currently set to have their CI/CD workflows triggered on every merge into master.  Use the following script to cancel all of the dependabot PR based workflows.

Script based on this StackOverflow answer: https://stackoverflow.com/a/60766849/645647

```bash
token=YOUR_GITHUB_PERSONAL_ACCESS_TOKEN # needs the 'repo' scope
repo=your_user/your_repo # mitre/heimdall2

# get all the workflow run ids -> https://github.com/mitre/heimdall2/actions/runs/{VERY_LONG_ID_NUMBER}
# might need to add in parameters to increase page size and/or a forloop to iterate over pages OR use the 'gh' tool which seems like it returns all results at once instead of paginating them
# might need to adjust the filter if it's not precisely cancelling any and all of dependabot's PRs' workflows
ids=$(curl -s -H "Authorization: token $token" \
     https://api.github.com/repos/$repo/actions/runs?per_page=100 | \
     jq '.workflow_runs[] | select(([.status] | inside(["in_progress", "queued"])) and (.head_branch | startswith("dependabot/"))) | .id')
# set ids to be a positional value that the for-loop iterates over
set -- $ids
# can't batch cancel workflows so have to iterate
for i; do curl \
     -H "Authorization: token $token" \
     -X POST "https://api.github.com/repos/$repo/actions/runs/$i/cancel"; done
```