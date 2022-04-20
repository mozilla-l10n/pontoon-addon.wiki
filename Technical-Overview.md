## Languages and frameworks
- TypeScript/JavaScript + [React](https://reactjs.org/) + [WebExtensions API](https://developer.mozilla.org/Add-ons/WebExtensions)
- HTML
- CSS

## Tools

### Building in a container
To build the add-on in a container, have Make and [Docker](https://docs.docker.com/get-docker/) (suffix `_in_docker`) or [Podman](https://podman.io/) (suffix `_in_podman`) installed locally.
- `make all[suffix]` (e.g. `make all_in_docker`) re-installs all dependencies, runs all tests and builds the add-on, all in a container.
  - Run this command the first time you clone this project, or when you suspect the project got broken.
- `make prepare[suffix]` re-installs all dependencies in a container.
  - Run this command whenever you update any dependencies, or after first clone.
- `make build[suffix]` builds the add-on inside a container.
  - Run to build the add-on.
- `make test[suffix]` runs all tests inside a container.
  - Run to verify CI.
- `make watch[suffix]` re-builds the add-on source code every time it changes.
  - Use for development. In Firefox about:debugging, load the add-on by selecting `src/manifest.json`.

### Building locally
To build the add-on directly on your machine, install Make, [Node.js 16](https://nodejs.org/en/download/), [Yarn 1.22](https://classic.yarnpkg.com/en/docs/install) and [jq](https://stedolan.github.io/jq/) (to package for Chromium based browsers).
- `make`/`make all` re-installs all dependencies, runs all tests and builds the add-on.
  - Run this command the first time you clone this project, or when you suspect the project got broken.
- `make prepare` re-installs all dependencies.
  - Run this command whenever you update any dependencies, or after first clone.
  - Run to build the add-on and verify all CI.
- `make build` builds the add-on into _./dist/web-ext_ folder and runs code style checks.
  - Run to build the add-on.
- `make test` runs all tests.
  - Run to verify CI.
- `make watch` re-builds the add-on source code every time it changes.
  - Use for development. In Firefox about:debugging, load the add-on by selecting `src/manifest.json`.

For building on Windows machines or anywhere you don't necessary have Make, there are equivalent `yarn` commands (except for `all`).

#### For extreme cases
- `git clean -fdX` cleans all extra files not tracked in the repository, including all _dist_ artifacts and _node_modules_ folders.

### GitHub Actions (CI)
- `make build_in_docker && make test_in_docker` is run for all PRs and also in the default repository branch. For tagged (release) commits artifacts are also uploaded to [GitHub Releases](https://github.com/MikkCZ/pontoon-addon/releases).

## Architecture overview
Pontoon Add-on uses WebExtension API. The general anatomy of WebExtensions is best [described on MDN](https://developer.mozilla.org/Add-ons/WebExtensions/Anatomy_of_a_WebExtension). In the Pontoon Add-on source code, individual files (and JavaScript classes) are organized into subfolders based on the related feature and context they run in. The top-level files and their header comments should give you and overview, what is each folder about.

### WebExtension contexts
All contexts of a WebExtension are defined in central [_manifest.json_](https://developer.mozilla.org/Add-ons/WebExtensions/manifest.json). You can imagine each context like a HTML website with some CSS and JS included + some extra WebExtensions API available. Some of the contexts have dedicated *nested* packages using Yarn workspaces, Lerna and built using webpack. In the future this separation should help when introducing React.
#### Background page
- Scripts in the **background page** run the whole time Firefox is open and the add-on is installed and enabled. Registration of elements that are direct part of the browser UI (toolbar button, address bar button) or data updates are happening here.
- The code is placed in _src/packages/background_ and some also in _src/packages/commons_.
#### Browser action
- **Browser action** is the popup, that opens when you click the toolbar button. All scripts live only when the popup is opened. Closing it is like closing a tab with a regular website - all scripts are terminated.
- The code of the toolbar button popup is placed in _src/packages/toolbar-button_.
#### Page action
- **Page action** is the popup, that opens when you click the icon in the address bar. The lifespan is the same here as for the browser action.
- The code of the address bar action popup is placed in _src/packages/address-bar_, backed by _src/packages/background/PageAction.js_ which can interact with other objects living in the background context.
#### Options page
- The add-on **options page** is accessible from the toolbar button context menu or via add-ons manager.
- The UI code is in _src/packages/options_ and is backed mainly by _src/packages/commons/js/Options.js_ to store are retrieve all preferences.
#### Content scripts
- **Content scripts** are injected into regular websites loaded in browser tabs, where they have the same access to the page as any JavaScript, that is part of it, but can also communicate via messages with the code running in the background context.
- All content scripts are _src/packages/content-scripts_, as they are really isolated and cannot directly communicate with any other objects.
