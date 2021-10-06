##  Prerequisites
Heroku is where the demo dash is located - Heroku promote

Command to build the Docker container while in Zscaler - Yarn repo mirror 

Build the Docker container
Change the image version in the old container

Robert needs to give more people access to Heroku so we can update the release there when we push out a new release.

Make a mention somewhere about maybe needing to use the artifactory when building the images manually behind zscaler.

Make sure the migration process works properly by building the new version in docker, standing up the old one, log in/register/etc, stop the container, and then stand up the new one (so it uses the old db volume), then click around to make sure nothing broke.


## Performance Steps
### Step 1
