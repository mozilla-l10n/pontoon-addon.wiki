## Languages and frameworks
- JavaScript + [React](https://reactjs.org/) or [Webpack](https://webpack.js.org/) + [WebExtensions API](https://developer.mozilla.org/Add-ons/WebExtensions)
- HTML
- CSS

## Tools
To build the add-on you need to install:
- [Yarn](https://yarnpkg.com/docs/install)
- [jq](https://stedolan.github.io/jq/) (to package for Chromium based browsers)

For quick build it's enough to have Make and Docker (or Podman).

### Make scripts (for local or CI build in a container)
- `make prepare_in_docker`/`make prepare_in_podman` installs all dependencies via a container.
- `make build_in_docker`/`make build_in_podman` downloads jq and runs `yarn build` inside a container.

### Yarn scripts (for development)
- `yarn clean-build` cleans all artifacts and caches and builds completely from scratch.
  - Run this command after cloning the repository to setup the project and build it for the first time.
- `yarn install --frozen-lockfile && yarn bootstrap` installs all dependencies.
  - Run this command whenever you update any dependencies.
- `yarn test` checks the code style with _eslint_ and runs tests.
  - Run this command (or `yarn build`) before creating any new commit.
- `yarn build` builds all sub-modules, checks the whole extension with _web-ext lint_, packs versions for Firefox and Chrome into _./build/web-ext_ folder and builds code documentation in _./build/docs_. Also runs `yarn test` automatically.
- `yarn clean` cleans all _build_ artifacts.
- `yarn clean-all` cleans all _build_ artifacts and _node_modules_ folders.
- `git clean -fdX` is not a Yarn script, but cleans all extra files not tracked in the repository, including all _build_ artifacts and _node_modules_ folders.

### GitHub Actions (CI)
- `make build_in_docker` is run for all PRs and also for each commit in _master_ branch from which the code documentation is uploaded to [GitHub pages](https://mikkcz.github.io/pontoon-addon/). For tagged (release) commits in _master_ some artifacts are also uploaded to [GitHub Releases](https://github.com/MikkCZ/pontoon-addon/releases).

## Architecture overview
Pontoon Add-on uses WebExtension API. The general anatomy of WebExtensions is best [described on MDN](https://developer.mozilla.org/Add-ons/WebExtensions/Anatomy_of_a_WebExtension). In the Pontoon Add-on source code, individual files (and JavaScript classes) are organized into subfolders based on the related feature and context they run in. The top-level files and their header comments should give you and overview, what is each folder about. For the purpose of specific classes, please check the [generated code documentation](https://mikkcz.github.io/pontoon-addon/).

### WebExtension contexts
All contexts of a WebExtension are defined in central [_manifest.json_](https://developer.mozilla.org/Add-ons/WebExtensions/manifest.json). You can imagine each context like a HTML website with some CSS and JS included + some extra WebExtensions API available. Some of the contexts have dedicated *nested* packages using Yarn workspaces, Lerna and built using webpack. In the future this separation should help when introducing React.
#### Background page
- Scripts in the **background page** run the whole time Firefox is open and the extension is installed and enabled. Registration of elements that are direct part of the browser UI (toolbar button, address bar button) or data updates are happening here.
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
