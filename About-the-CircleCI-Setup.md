CircleCI is a tool for managing Continuous Integration. It allows us to more easily build and test all code being worked on by our team.

## Our setup

Our CircleCI setup is controlled via the `config.yml` file in our `.circleci` folder in the main directory. Our setup features one workflow with four jobs (two of which are restricted by branch).

## Jobs

A push from any branch will trigger a minimum of two jobs &mdash; `build` and `test`. Two others &mdash; `publish_rc_package` and `publish_production_package` &mdash; are branch restricted to the release/hotfix branches and the master branch respectively. Most of the jobs use the default docker image `circleci/node:7.10`.

### Build

The `Build` job performs four steps:

1. `checkout`: This checks the source code out to the desired working directory (in our case this is `~/rivet-collapsible`)

2.  Restore node modules.

3. Install any dependencies not provided from step 2. `npm install`

4. Save node modules cache.

5. Build the components. `npm run build`

###  Test

The `Test` job uses our default docker image `cypress/base:8`. This job has six steps:

1. &mdash; 4. are identical to the `build` job.

5. Start headless gulp server. `npm run headless`

6. Run Cypress tests. `npm test`

### publish_rc_package

The `publish_rc_package` job handles publishing packages with the `rc` tag to npm. It is restricted to `release` and `hotfix` branches.

1. &mdash; 4. are identical to the `build` job.

5. Authenticate with the npm registry. This creates a `.npmrc` file.

6. Run `publish_rc.sh` bash script.
   * Get the version number from the branch name. (Ex. release/0.2.3)
   * Update the `package.json` with the version number and CircleCI build number. (Ex. 0.2.3-rc.127)
   * Publish to the `rc` tag on npm.
   * If npm publish is successful, push the changes to the `package.json` file and `dist` folder to github.

### publish_production_package

The `publish_production_package` job handles publishing production packages to npm. It is restricted to the `master` branch. It is very similar to `publish_rc_package` except that it skips the process of determining the version number.