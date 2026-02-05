Welcome to the jsonqa2md wiki!

For now the wiki is used to store unordered notes...

## Release
These are the steps needed to create a release.

### :construction: Prepare Main branch
1. checkout `main`: `git checkout main`
1. update: `git pull`
1. update the version number to '#.#.#' in `package.json` and `jsdoc.conf.json`
1. commit: `git commit -a -m 'Release v#.#.#'`
1. push: `git push origin main`

### :rocket: Create Github release and publish demo
1. create a github release with the 'v#.#.#' tag on `main` 
(this will trigger the CI and create the stable build on the `gh-pages` branch

### :construction: Post steps
1. update the version number to '#.#.#-beta.0' in `package.json` and `jsdoc.conf.json`
1. commit: `git commit -a -m 'Bump version to v#.#.#-beta.0'`
1. push: `git push origin main`