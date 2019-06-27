Official releases:

* Checkout `develop` branch
* Pull `develop` from `origin`
* Update changelog version
  * Change `next` to version
  * Commit change and push to `develop`
* Run `yarn build`
* Run `yarn lerna publish`
  * Select new version
  * Review changes
  * Confirm publish
* Update GitHub [Releases](https://github.com/JoinColony/colonyJS/releases)
  * Select new tag
  * Create release with latest changelog
* Merge `develop` into `master`
  * Use version as PR title

Unofficial releases:

* Checkout `develop` branch
* Pull `develop` from `origin`
* Update changelog version
  * Change `next` to version
  * Commit change and push to `develop`
* Run `yarn build`
* Run `yarn lerna publish`
  * Select new version (use custom with a `beta` tag)
  * Review changes
  * Confirm publish
* Update GitHub [Releases](https://github.com/JoinColony/colonyJS/releases)
  * Select new tag
  * Create release with latest changelog
