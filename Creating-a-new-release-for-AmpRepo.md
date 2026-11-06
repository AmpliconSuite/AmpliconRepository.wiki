  1. Go to the releases page: https://github.com/AmpliconSuite/AmpliconRepository/releases
  2. Draft a new release.
  3. Click **Choose a tag** and create a tag using:

     `v<major>.<minor>.<patch>_<MMDDYY>`

     Example: `v2.18.0_071526`

  4. Use the tag as the release title.
  5. Generate release notes.
  6. Publish the release.
  7. Wait for the **On Release** GitHub Action to finish. It updates `caper/version.txt`, commits that change to `main`,
  and force-moves the release tag to the version commit.
  8. SSH into the target EC2 instance and take the [operator lock](Operator-lock). On prod, use `amplicon-prod` and `caper`. The checkout on the server needs to include `ops_lock.py`. If it doesn't yet, take the lock right after `git checkout` in step 10.

     ```bash
     export OPS_LOCK_HOLDER=human:<you>     # an agent uses claude:<session id>
     OPS="docker exec -w /srv -e OPS_LOCK_HOLDER -e OPS_LOCK_TOKEN amplicon-dev /opt/venv/bin/python"

     $OPS ops_lock.py --expect-db caper-dev status    # if someone holds it, talk to them or use wait
     $OPS ops_lock.py --expect-db caper-dev acquire --owner <you> --reason "deploying <release-tag>" --ttl 1h   # longer if rebuilding the image
     export OPS_LOCK_TOKEN=<the token it printed>
     ```

  9. Go to `/admin-prepare-shutdown/` from the admin menu on the target site, confirm no background tasks are running, and
  enable shutdown mode.

     Or from the same shell, which refuses `on` if you don't hold the lock:

     ```bash
     $OPS shutdown_mode.py --expect-db caper-dev status
     $OPS shutdown_mode.py --expect-db caper-dev on    # refuses while tasks run
     $OPS shutdown_mode.py --expect-db caper-dev wait  # blocks until none run
     ```

  10. In the running checkout:

      ```bash
      cd /home/ubuntu/AmpliconRepository-dev    # or AmpliconRepository-prod
      source caper/config.sh
      git fetch --tags --force origin
      git checkout tags/<release-tag>
      ```

  11. If `requirements.txt` or `Dockerfile` changed, rebuild the Docker image from the build checkout:

      ```bash
      cd /home/ubuntu/ampRepo_for_docker_build/AmpliconRepository
      git fetch --tags --force origin
      git checkout tags/<release-tag>
      source /home/ubuntu/AmpliconRepository-dev/caper/config.sh   # or prod config
      docker build -t genepattern/amplicon-repo:${AMPLICON_ENV} .
      ```

  12. Restart:

      For source-only changes:

      ```bash
      cd /home/ubuntu/AmpliconRepository-dev    # or AmpliconRepository-prod
      source caper/config.sh
      /home/ubuntu/stop-and-start-repo.sh
      ```

      If the Docker image was rebuilt, recreate the app container:

      ```bash
      cd /home/ubuntu/AmpliconRepository-dev    # or AmpliconRepository-prod
      source caper/config.sh
      docker stop amplicon-${AMPLICON_ENV}
      docker rm amplicon-${AMPLICON_ENV}
      ./start-server.sh
      ```

  13. Verify the running container:

      ```bash
      docker ps --filter name=amplicon-${AMPLICON_ENV}
      docker exec amplicon-${AMPLICON_ENV} bash -lc 'source /opt/venv/bin/activate && python -c "import
      AmpliconSuiteAggregator as a; print(a.__version__)"'
      ```

  14. Smoke-test the site.
  15. Return to `/admin-prepare-shutdown/` and disable shutdown mode.

      From a shell: `$OPS shutdown_mode.py --expect-db caper-dev off`
  16. Release the lock: `$OPS ops_lock.py --expect-db caper-dev release`
  17. Repeat the deploy process for production after dev has been validated.
