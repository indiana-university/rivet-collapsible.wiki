CircleCI is a tool for managing Continuous Integration. It allows us to more easily build and test all code being worked on by our team.

## Our setup

Our CircleCI setup is controlled via the `config.yml` file in our `.circleci` folder in the main directory. Our setup features one workflow with four jobs (two of which are restricted by branch).

## Jobs

A push from any branch will trigger a minimum of two jobs &mdash; `build` and `test`. Two others &mdash; `publish_rc_package` and `publish_production_package` &mdash; are branch restricted to the release/hotfix branches and the master branch respectively.

### Build

The `Build` job uses our default docker image `circleci/node:7.10`. This job performs four steps:

1. `checkout`: This checks the source code out to the desired working directory (in our case this is `~/rivet-collapsible`)

2.  Restore node modules.

3. Install any dependencies not provided from step 2. `npm install`

4. Save node modules cache.

5. Build the components. `npm run build`

###  Test

The `Test` job uses our default docker image `cypress/base:8`. This job performs six steps: