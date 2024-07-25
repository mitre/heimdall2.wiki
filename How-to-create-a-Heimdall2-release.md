>[!WARNING]
>**Anyone facilitating a release is expected to have basic fluency with the [GIT](https://www.git-scm.com/docs) as a DevOps tool used for source code management**

<details>
  <summary><h2>Creating a Release</h2></summary>

Follow the steps listed here to conduct a release for the SAF Heimdall application.

<details>
  <summary>1. Make sure your local Heimdall repo is up-to-date, install dependencies, and check latest commits.</summary>
    
1. Ensure you have the latest version of the Heimdall repository's master branch.
    - Use the command `git pull origin master` within the root directory.
2. Do not delete or modify the `yarn.lock` file, it should be identical to the one pulled from main.
    - If you are using Windows, then you must use WSL.
    - If using a VPN or proxy software, you might need to disable it or figure out a solution to provide any needed certs.
3. Run `yarn install --registry https://registry.npmjs.org`. Note that this may take a while and could require you to fix broken dependencies. 
    - It is recommended to delete the `node_modules` folder if it exists before installing dependencies in order to prevent conflicts.
    - We're using the `--registry` flag because using the regular yarn registry caused OpenSSL errors.
    - If you receive an openssl error, try referencing guidance in [this closed issue](https://github.com/yarnpkg/yarn/issues/6029)
    - Make sure that the `yarn install` completes successfully.
    - If the cypress command fails (exit code 1) turn cypress checking off by setting the `CYPRESS_INSTALL_BINARY` variable on the terminal that the `yarn` command is being executed:
      - Windows: `set CYPRESS_INSTALL_BINARY=0`
      - Linux / Mac: `export CYPRESS_INSTALL_BINARY=0`
4. Run `yarn frontend build`.  This will build the latest version of the Tailwind css for inclusion within Heimdall / the HTML export.  Make sure to commit the changes! (changes are commit directly to master)
     - use `git status` within the application's root directory to check for changes. If there are changes, use `git add <file1 file2 file3>` for all files that have changed, then `git commit -m "<message>"` followed by `git push` to commit these changes to master
5. Check the repository to identify if there has been a commit in the `frontend` since the last release. If there were none, make a new commit in `frontend`.
     - **How to Check**: To check if a commit to the `frontend` has been done since the last release go to the [releases page](https://github.com/mitre/heimdall2/releases), check the Draft release commits to determine if any of them were for the `frontend` of the application.
     - **Explanation**: At the moment, a commit in the Heimdall frontend directory is required so that Heimdall-lite has a version bump, allowing the Heimdall-lite version number to match the overall repository version number. If the version numbers do not match, a warning message reading 'Heimdall is out of date' will display on Heimdall-lite. 
     - use `git status` within the application's frontend directory (heimdall2/apps/frontend/) to check for changes. If there are changes, use the same steps as stated in the previous step.
     - **What to Change**: If there is no new commit in the Heimdall frontend, make a change to a file in a file within `apps/frontend`. For example, you could add a real or trivial change to a markdown file, .gitignore file, etc. 
     - *****Note:**** You can verify this step when running the `lerna` command in step 3, where you will see what will be released. If the frontend (`@mitre/heimdall-lite`) is not one of those items, return to the instructions above (step 1.4).*
</details>

<details>
  <summary>2. Update the necessary files in the root directory of the Heimdall2 repository</summary> 

- `VERSION` (with the new version number) 
     - The new version number will follow semantic versioning rules by incrementing one of three numbers of the format X.Y.Z (Major.Minor.Patch). 
         - If the new release only contains bug fixes to existing features (or dependency updates from dependabot), then increment he patch number (Z) by 1. 
         - If the new release contains new features that are backwards-compatible, then increment the minor version (Y). 
         - If the new release contains new features that significantly alter the core functionality of the application that aren't backwards compatible, then increment the major version (X). 
         - _**Note:** Major version increments are a significant decision - please discuss internally before considering changing the major version._
- `CHANGELOG` (Copy and paste from the draft release markdown)
     - Ensure that the text for the new release follows the same format as the text contained by the previous releases in this file.
    - ***Note:** There might not be a draft release until a human-origin commit has been merged (i.e. the dependabot PRs being merged will not trigger the draft release workflow in some cases)*

- Commit and push the changes. You can commit directly to master.
</details>

<details>
  <summary>3. Create a release tag using lerna</summary>
   
  - Run `npx lerna version v2.x.x` within the application root directory. Use the same version number that you used from the VERSION and CHANGELOG file changes.
  - You will be asked - `? Are you sure you want to create these versions?` type `y` for Yes
    - The results from the lerna command should like something like below. If `@mitre/heimdall-lite` is not shown, go back to step 1.

```sh
lerna notice cli v5.6.2
lerna info current version 2.8.2
lerna info Looking for changed packages since v2.8.2

Changes:
 - heimdall-server: 2.8.1 => 2.8.3 (private)
 - @mitre/heimdall-lite: 2.8.2 => 2.8.3
 - @heimdall/cypress-tests: 2.8.1 => 2.8.3 (private)
```


  - To check if the step finished successfully go to the [Releases](https://github.com/mitre/heimdall2/tags) page and ensure that a Tag with the same name you created is there (example v2.x.x).
  - Consider prioritizing the actions required for the release by canceling the Dependabot PRs. ([SEE BELOW](#cancelling-workflow-runs)). Heimdall uses Dependabot to keep dependencies up-to-date. Dependabot usually has a large number of PRs open, all of which will try to update when a push is made to the master branch. 

</details>

<details>
  <summary>4. Verify that the containerized versions of the application and their respective workflows function properly</summary>
   
1. Verify the containers push successfully to Docker Hub by looking at the workflow status of [Pushing Heimdall Lite to Docker Hub](https://github.com/mitre/heimdall2/actions/workflows/push-lite-to-docker.yml) and [Push Heimdall Server to Docker Hub](https://github.com/mitre/heimdall2/actions/workflows/push-server-to-docker.yml). They should be triggered by the commit generated by Lerna.
  - _**Note:** This may require clearing cache or running incognito_

![Build Status Indicators](https://raw.githubusercontent.com/mitre/docs-mitre-inspec/master/images/Verify%20Heimdall%20Docker%20Hub%20Build%20Passes.png)

_****NOTE:**** If this is your first time running Heimdall via the docker image, consider referencing the [README](https://github.com/mitre/heimdall2#heimdall-server---docker)._

2. Generate the docker secrets by executing the script `./setup-docker-env.sh`
    - The script creates a .env (same directory that the script is executed) with all of the necessary key-pair values to run the docker container. 
    - When running this script, input `1d` for the JWT_EXPIRE_TIME, `y` for enabling API keys, and `127.0.0.1` for FQDN/hostname/IP.
    - Remove any existing database content: `rm -rf data/` on Windows use `rmdir /s /q data`
3. Pull the image for testing.
    - To pull the latest version of Heimdall from DockerHub:
       - Make sure the action that updates DockerHub has finished running before you try to pull this image.
       - Edit your `docker-compose.yml` and change the server `image: mitre/heimdall2:release-latest` to `image: mitre/heimdall2:latest`. _Note that the `latest` tag for Heimdall in DockerHub reflects the current state of the master branch, while `release-latest` reflects the last tagged release._
       - Run `docker compose pull` to ensure you have the latest container images specified in your `docker-compose.yml`; 
    - If you want to build the image locally (not recommended):
       - Edit your `docker-compose.yml` and change `image: mitre/heimdall2:release-latest` to `build: .`
       - Run `docker compose build`.
       - **NOTE: Building this on a company network may not work given that building this image requires access to the internet and the image will not have company specific certificates.**
5. Ensure the container starts successfully. 
    - Run `docker compose up`. 
    - Access Heimdall in your browser at `127.0.0.1` _**Note:** You will get a self-signed certificate warning from your browser if you did not provide your own; this is not a problem for testing purposes_.
    - Afterwards, you can kill your running containers with CTLR+C and then `docker compose down`. You can remove all of these containers with `docker system prune`.

</details>

<details>
  <summary>5. Validate and promote the Heroku deployment</summary>

1. It can take some time to automatically push out a new deployment. Verify that [mitre-heimdall-staging](https://mitre-heimdall-staging.herokuapp.com/) has been deployed by checking the version number. **If it has been automatically deployed, move to step 5.2. If it has not updated, you can manually deploy it with the instructions below (5.1).** 
     - To manually deploy on Heroku:
      - Login to [Heroku](https://dashboard.heroku.com/teams/mitre-saf/apps):
      - Click the mitre-saf workspace if it is not already selected ![Heroku Login](https://github.com/mitre/heimdall2/assets/32680215/ac1f62cc-3a55-4cb9-9799-0ba50caeddf3)
      - Click on drop down menu then "Deploy a branch..." ![Heroku Deploy](https://user-images.githubusercontent.com/112198118/211410566-efe52643-97c0-40fb-8852-c0d306a3d3fe.png)
      - Make sure that master is selected
      - You may be prompted by GitHub to login
      - Click "Deploy"![Deploy](https://github.com/mitre/heimdall2/assets/32680215/f3df468a-27af-4f54-925a-aff26722f1b1)

2. Verify the staging environment before promoting to production by validating the functionality below. If there are issues, address them with the team prior to moving forward with the release.
    - Uploading an Evaluation and Profile
    - Compare View
    - Filtering
    - Database Storage 
    - OAuth Login
    - Results Table / Marking Results as Viewed
    - Exports
    - Tags (note: you can change tags from the Load modal and from inside the results view itself in the top left of the screen; try both)
    - Groups
    - API keys
3. Promote `mitre-heimdall-staging` to production in [Heroku](https://dashboard.heroku.com/teams/mitre-saf/apps)
    - _**Note:** If you receive an error rather than the picture below, you may not have the proper authorization. In this case, reach out to the team to request proper authorization._
![Screenshot 2023-06-13 at 9 20 43 AM](https://github.com/mitre/heimdall2/assets/32680215/7a442916-acdc-48bc-b7d0-7e52e23b16dc)
    - The production deployment should now say "Deploy at:" with the current time, and clicking "Open App" should take you to the version of Heimdall you just promoted.

</details>

<details>
  <summary>6. Update and publish the release.</summary>
   
   - Associate the [release](https://github.com/mitre/heimdall2/releases) with the tag created by Lerna.
   - Click on the edit (pencil) icon of the draft release
![image](https://github.com/mitre/heimdall2/assets/13986875/bf2ba0b0-cb22-468c-82ce-3688343dff14)
   - Update the content on the `Write` panel as follows:
     - Remove "## New Features" and "## Bug Fixes" header if they exist
     - Add the header "## What's New" in the description if there were any content under the previously removed headers
     - Keep the dependabot PRs updates under the header "## Dependency Updates"
   - Update the tag by using the dropdown menu on the draft release page. At first, it will be populated with the string `untagged` followed by a long hash. Click the dropdown, delete the existing tag string, and pick the correct version from the list that should appear.

<img width="709" alt="Screen Shot 2023-01-03 at 4 01 02 PM" src="https://user-images.githubusercontent.com/57142072/210441752-b352373c-83bb-4f3f-a5dc-2c5d8b10bbb9.png">

   - Click `Publish Release`
     - _**Note:** You may need to cancel extraneous workflows again._ ([SEE BELOW](#cancelling-workflow-runs))

![PublishRelease](https://github.com/mitre/heimdall2/assets/13986875/0bed1ef4-f9d2-43a3-8270-aaf9748d79fc)


</details>

<details>

  <summary>7. Validate that the workflows associated with the release succeeded.</summary>

<div align="center">

<img width="635" alt="image" src="https://github.com/mitre/heimdall2/assets/2015821/d6f84d3e-a282-4a71-837d-7d7d1b015666">

</div>

   - Heimdall Lite and Heimdall Server should both have successfully been pushed to the appropriate repositories (Dockerhub, Ironbank, hopefully Github Container Registry soon)
       - To check if the sophos pipeline succeeded you can check Ironbank to see if the merge request for the deployment appears at [Iron Bank Repository](https://repo1.dso.mil/dsop/mitre/security-automation-framework/heimdall2/-/merge_requests)
   - The 'Deploy to Github Pages' workflow completing triggers the 'pages build and deployment' workflow, which is what actually updates heimdall-lite.mitre.org (see #8)
   - The Github Packages/NPM workflow may fail. This is expected because the overall workflow attempts to publish individual components (Heimdall Lite, InSpecJS, HDF Converters) and the overall workflow will fail if one of the components has not been updated in this release. Click on the [workflow that ran](https://github.com/mitre/heimdall2/actions/workflows/push-to-npm.yml) to confirm the components that were updated this release were actually published.

</details>

<details>
  <summary>8. Validate heimdall-lite.mitre.org works</summary>

- Go to [heimdall-lite.mitre.org.](https://heimdall-lite.mitre.org/)
- Hard refresh the website to get the latest (you may have to wait several minutes for the Heroku promotion to be in effect).
- Confirm that there is no warning message about the version on the screen.

</details>

<details>
  <summary>9. <strong>Recommended</strong>: Update and Release the SAF CLI</summary>

- Wait for the npm workflows to finish before releasing the SAF-CLI release. Monitor [Push-To-NPM](https://github.com/mitre/heimdall2/actions/workflows/push-to-npm.yml) Action to validate completion. _**Note:** Any components of the monorepo that do not have a new version (ex: InSpecJS, HDF Converters) may appropriately fail to push to npm because they do not have an updated version._
- Follow the [SAF CLI release instructions](https://github.com/mitre/saf/wiki/Creating-a-Release-of-the-SAF-CLI)
- _**Note:** This action may fail if HDF-Converters and/or InspectJS does not have a version update. Refer to the results of the `lerna` command previously ran_

</details>

</details>

***
<details>
  <summary><h2>Workflow Map to Release Step</h2></summary>

|Workflow Name |Action|Triggered |Release Step|
|-|-|-|:-:|
|[push-lite-to-docker.yml](https://github.com/mitre/heimdall2/blob/master/.github/workflows/push-lite-to-docker.yml)|Push Heimdall Lite to Docker Hub on every merge to master and tag as latest|on push to master|Step 4|
|[push-server-to-docker.yml](https://github.com/mitre/heimdall2/blob/master/.github/workflows/push-server-to-docker.yml)|Push Heimdall Server to Docker Hub on every merge to master and tag as latest|on push - master|Step 4|
|[release-lite-to-docker.yml](https://github.com/mitre/heimdall2/blob/master/.github/workflows/release-lite-to-docker.yml)|Push Heimdall Lite to docker on every release and tag as release-latest and version|on release - publish|Step 6|
|[release-server-to-docker.yml](https://github.com/mitre/heimdall2/blob/master/.github/workflows/release-server-to-docker.yml)|Push Heimdall Server to Docker Hub on every release and tag as release-latest and version|on release - publish|Step 6|
|[push-to-npm.yml](https://github.com/mitre/heimdall2/blob/master/.github/workflows/push-to-npm.yml)|Push Heimdall-Lite to NPM and GitHub Packages and Push InspecJs to NPM|on release - publish|Step 7|
</details>

***
<details>
  <summary><h2>Cancelling workflow runs</h2></summary>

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
</details>

***

<details>
  <summary><h2>Heimdall Heroku Database Maintenances</h2></summary>
Heimdall is hosted in Keroku, there are two instances, one for staging, and another for production. Both instances use the Heroku Postgres add-on where Heimdall Server stores its content. If there is a need to do any database maintenances, it can be accomplished locally using the appropriate Heroku
Postgres credentials.

### Database Exceeds Size Limit
If Heroku notifies that the database size limit (based on the PLAN being used - we are using essential-0, it has a limit of 1GB ) is or has been exceeded, follow these procedures to reduce its size.

* [Backup the Database](https://devcenter.heroku.com/articles/heroku-postgres-backups#manual-backups)
* Delete data from the database as needed - [Use pgAdmin4 to Connect to Heimdall Heroku Postgres Instances](#use-pgAdmin4-to-connect-to-heimdall-heroku-postgres-instances) or
* [Reset the Database](https://data.heroku.com/datastores/f740da1d-4f71-4d51-b92e-2699c8ed8ba7#administration)


>_**NOTES:**_<br>
>PGBackups stores backups in a [compressed binary format](https://www.postgresql.org/docs/current/app-pgdump.html). The backups include commands to recreate indexes instead of storing the indexes themselves.<br>
>The backups are store in Heroku Datastores for the database. The mitre-heimdall datastore is located [here](https://data.heroku.com/datastores/f740da1d-4f71-4d51-b92e-2699c8ed8ba7#durability)<br>
>_Reset Database_ - resets the database to its originally-provisioned state, deleting all data inside it. This action may require that the session table be created manually, see [How to Create the `session` Table](#how-to-create-the-session-table)


### Connect to Heroku via Heroku CLI
If operating within a restrictive network environment an organization chain certificate may be needed.
After obtaining the necessary certificate create an environment variable called NODE_EXTRA_CA_CERTS and set it to point to the certificate

Test the connection by using the CLI: `heroku login`

For additional information see [Quick Start: Heroku Connect CLI](https://devcenter.heroku.com/articles/quick-start-heroku-connect-cli)

### How to get Heimdall Heroku Postgres Credentials
To retrieve the database credentials install [The Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli), and use the heroku CLI to retrieve the connection information for both Heimdall instances (staging and production).

To get the credential for the staging instance use:
  `heroku pg:credentials:url DATABASE -a mitre-heimdall-staging`

To get the credential for the production instances use:
  `heroku pg:credentials:url DATABASE -a mitre-heimdall`

See [Connecting to Heroku Postgres](https://devcenter.heroku.com/articles/connecting-heroku-postgres) for additional information

### Use pgAdmin4 to Connect to Heimdall Heroku Postgres Instances 
The pgAdmin4 from PostgreSQL Tools can be use to establish a connection to the Heimdall Heroku Database. Use the output of the `heroku pg:credentials:url` CLI command to obtain the necessary information to add a server to pgAdmin4.

Follow the instruction below to setup a connection to a Heroku Postgres.
<div align="center">

![image](https://github.com/user-attachments/assets/4892b550-2800-4dfc-8380-52504861369c)

![image](https://github.com/user-attachments/assets/13f8b673-1329-4d06-a944-146809c159a5)

![image](https://github.com/user-attachments/assets/e4f9cfbb-5bc8-4698-8be3-791ac94ffe10)

![image](https://github.com/user-attachments/assets/b9a1684c-5a35-4655-9d41-95879b89e69f)

</div>

### How to Create the `session` Table
To manually create the `session` table connect to the database using [pgAdmin4](#use-pgAdmin4-to-connect-to-heimdall-heroku-postgres-instances) open a `Query Tool` panel and invoke this `SQL` command:

`CREATE TABLE public."session"(
  sid character varying(255) NOT NULL,
  sess json NOT NULL,
  expire timestamp with time zone NOT NULL,
  CONSTRAINT session_pkey PRIMARY KEY(sid)
);`


</details>
