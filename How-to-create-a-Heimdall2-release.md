##  Prerequisites

* Most recent commit of the heimdall2 repo 
* An account in Heroku
* Heroku is connected to GitHub - so it gets updated when we push to main
Heroku is where the demo dash is located - Heroku promote

Command to build the Docker container while in ZScaler - Yarn repo mirror 


Build the Docker container
Change the image version in the old container

Robert needs to give more people access to Heroku so we can update the release there when we push out a new release.

Make a mention somewhere about maybe needing to use the artifactory when building the images manually behind zscaler.

Make sure the migration process works properly by building the new version in docker, standing up the old one, log in/register/etc, stop the container, and then stand up the new one (so it uses the old db volume), then click around to make sure nothing broke.


## Performance Steps
* Ensure you have the latest commits: `git pull`
* Create a release tag and update version numbers: `npx lerna version v2.x.x`
* Check the docker container builds and verify the deploy preview updates to the latest version:




