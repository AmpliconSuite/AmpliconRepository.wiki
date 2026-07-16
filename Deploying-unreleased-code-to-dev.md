# Deploying unreleased code to the development server

  This process allows a branch or individual commit to be tested on the AmpliconRepository development server without
  creating a tagged GitHub release.

  Use this process for temporary testing on **dev only**. Production deployments should follow [Creating a new release for
  AmpRepo](https://github.com/AmpliconSuite/AmpliconRepository/wiki/Creating-a-new-release-for-AmpRepo).

  ## When this process is appropriate

  This workflow is suitable for source-only changes such as:

  - Python code, including `caper/caper/views.py`
  - Django templates
  - JavaScript or CSS
  - Other files mounted into the running application container

  The running repository checkout is mounted directly into the Docker container. Therefore, source-only changes do not
  require rebuilding the Docker image.

  Do not use this abbreviated process without additional planning if the change includes:

  - `requirements.txt`
  - `Dockerfile`
  - Database migrations
  - Environment or secret configuration
  - Infrastructure changes

  Changes to `requirements.txt` or `Dockerfile` require rebuilding the Docker image.

  ## 1. Test and push the branch

  Make and test the changes locally, then commit and push the branch:

  ```bash
  git add <changed-files>
  git commit -m "Description of change"
  git push -u origin <branch-name>
```

  Record the exact commit being tested:

  git rev-parse HEAD

  Using an exact commit SHA makes the deployment reproducible even if additional commits are later pushed to the branch.

  ## 2. Prepare the development server

  If users may be creating or editing projects, visit /admin-prepare-shutdown/ on the development site:

  1. Confirm that no background tasks are running.
  2. Enable shutdown mode.

  Then SSH into the development EC2 instance.

  ## 3. Inspect the current dev checkout

  Load the dev environment and enter the running checkout:

  cd /home/ubuntu/AmpliconRepository-dev
  source caper/config.sh

  Check for unexpected server-side changes:

  git status --short

  If tracked files have local modifications, stop and investigate them before changing revisions. Do not discard unknown
  changes.

  Record the currently deployed commit in case a rollback is needed:

  git rev-parse HEAD
  git log -1 --oneline

  ## 4. Check out the test commit

  Fetch the latest repository state:

  git fetch origin

  The preferred approach is to deploy the exact commit recorded earlier:

  git checkout --detach <commit-sha>

  Alternatively, deploy the latest commit from the remote branch:

  git checkout --detach origin/<branch-name>

  Confirm what is about to run:

  git log -1 --oneline
  git status --short

  ## 5. Restart the application

  Python code is loaded by Gunicorn when its workers start, so the application must be restarted:

  /home/ubuntu/stop-and-start-repo.sh

  A Docker image rebuild is not required for ordinary source-only changes.

  During startup, the existing server process also synchronizes static files to the environment's S3 static-files location.

  ## 6. Verify the deployment

  Confirm the application container is running:

  docker ps --filter name=amplicon-${AMPLICON_ENV}

  Inspect recent logs if necessary:

  tail -n 100 logs/gunicorn.log
  tail -n 100 logs/stdout.txt

  Smoke-test at minimum:

  - The home page
  - A CCLE project page
  - A CCLE sample page
  - The page or action affected by the change

  If shutdown mode was enabled, return to /admin-prepare-shutdown/ and disable it after verification.

  ## Version-display caveat

  Deploying an untagged commit does not run the GitHub release workflow and therefore does not update caper/version.txt.

  The site may continue displaying the most recent tagged release even though dev is running an unreleased commit. Use the
  following command to identify the code actually running:

  cd /home/ubuntu/AmpliconRepository-dev
  git rev-parse HEAD
  git log -1 --oneline

  Record the deployed commit SHA when communicating test results.

  ## Rolling back

  To return to the commit that was running before the test:

  cd /home/ubuntu/AmpliconRepository-dev
  source caper/config.sh
  git checkout --detach <previous-commit-sha>
  /home/ubuntu/stop-and-start-repo.sh

  Alternatively, restore a known tagged release:

  git fetch --tags --force origin
  git checkout tags/<release-tag>
  /home/ubuntu/stop-and-start-repo.sh

  Verify the site again after rollback.

  ## Promoting the change to production

  After the change has been tested successfully on dev:

  1. Merge the change into main through the normal pull-request process.
  2. Create a tagged GitHub release.
  3. Follow Creating a new release for AmpRepo
     (https://github.com/AmpliconSuite/AmpliconRepository/wiki/Creating-a-new-release-for-AmpRepo) to deploy the release to
     production.