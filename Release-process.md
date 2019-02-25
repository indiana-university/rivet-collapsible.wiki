The Rivet collapsible add-on uses a combination of [GitFlow](https://danielkummer.github.io/git-flow-cheatsheet/) and [CircleCI](https://circleci.com/docs/) to control the build and release process. Following the GitFlow model, new releases are created from `develop`, and eventually merged into `develop` and `master`. When a push is made from a release branch, CircleCI will ensure that the package builds correctly, then runs the Cypress tests for the components, and pushes the package to npm with an `rc` tag.

Before moving forward, first make sure that you have [GitFlow setup](https://danielkummer.github.io/git-flow-cheatsheet/) on your local environment.

## Creating a release

To create a new release, make sure you are on `develop`. Next `pull` any available changes to your local copy. You can now start your release.

```
git checkout develop
git pull
git flow release start x.x.x
```

If your release is ready for consideration, you can now publish it.

```
git flow release publish x.x.x
```

Upon publish (and every subsequent push), CircleCI will build, test, and publish the package to npm with an `rc` tag. During this process, CircleCI will update the version in your `package.json` file. **You will need to pull your release after every publish and push.**

## Finishing a release

When you are ready, submit a pull request with a review request for [Levi](https://github.com/levimcg), [Rachel](https://github.com/illusivesunrae), or [Scott](https://github.com/scottanthonymurray). If changes are requested, make them. Once the PR is approved, update the `package.json` version to the appropriate release number. **You must include `[skip ci]` at the end of your commit message.** Finally, `finish` your release.

```
git add .
git commit -m "Updated package.json to version x.x.x [skip cli]"
git push
git flow release finish -p x.x.x
git push origin --tags
```

This process will merge the `release` into `master`, associate it with a release tag, back-merge `release` into `develop`, remove `release`, and push the changes and tags to the repository. This will trigger CircleCI to start the build-test-publish process for `master`, publishing a new package version to npm.