## Languages and frameworks
- JavaScript + [WebExtensions API](https://developer.mozilla.org/Add-ons/WebExtensions)
- HTML
- CSS

## Tools
To build the add-on you need to install [Yarn](https://yarnpkg.com/docs/install) first.

### Yarn scripts
- `yarn install` - installs all dependencies
  - Run this after cloning the repository to setup your development environment.
- `yarn test` - runs linters (_eslint_ + _web-ext lint_) over the JS source code
  - Run this command right after to ensure you are good to start, and also before creating any new commit.
- `yarn run doc` - generates JSDoc documentation from the JS source code into _./docs_ folder
- `yarn run build` - packs versions for Firefox and Chrome into _./web-ext-artifacts_ folder
- `yarn run clean` - cleans all artifacts (generated documentation or built extension packages)

### Travis CI
- `yarn test` is run for all PRs and each commit in _master_ branch
- `yarn run doc` is run for each commit in _master_ branch and the latest documentation [uploaded here](https://mikkcz.github.io/pontoon-tools/)
- `yarn run build` is run for each tagged commit in _master_ and the artifacts uploaded to [GitHub Releases](https://github.com/MikkCZ/pontoon-tools/releases)

## Architecture overview
Pontoon Tools add-on is a standard WebExtension. The general anatomy of WebExtensions is best [described on MDN](https://developer.mozilla.org/Add-ons/WebExtensions/Anatomy_of_a_WebExtension). In the Pontoon Tools source code, individual files (and JavaScript classes) are organized into subfolders based on the related feature and context they run in. The top-level files and their header comments should give you and overview, what is each folder about. For the purpose of specific classes, please check the [generated code documentation](https://mikkcz.github.io/pontoon-tools/).

### WebExtension contexts
All contexts of a WebExtension are defined in central [_manifest.json_](https://developer.mozilla.org/Add-ons/WebExtensions/manifest.json). You can image each context like a HTML website with some CSS and JS included + some extra WebExtensions API available.
#### Background page
- Scripts in the **background page** run the whole time Firefox is open and the extension is installed and enabled. Registration of elements that are direct part of the browser UI (toolbar button, address bar button) or data updates are happening here.
- The code is placed in _src/background_ and some also in _src/commons.js_.
#### Browser action
- **Browser action** is the popup, that opens when you click the toolbar button. All scripts live only when the popup is opened. Closing it is like closing a tab with a regular website - all scripts are terminated.
- The code of the toolbar button popup is placed in _src/toolbar-button_.
#### Page action
- **Page action** is the popup, that opens when you click the icon in the address bar. The lifespan is the same here as for the browser action.
- The code of the address bar action popup is placed in _src/address-bar_, backed by _src/background/PageAction.js_ which can interact with other objects living in the background context.
#### Options page
- The add-on **options page** is accessible from the toolbar button context menu or via add-ons manager.
- The UI code is in _src/options_ and is backed mainly by _src/commons/js/Options.js_ to store are retrieve all preferences.
#### Content scripts
- **Content scripts** are injected into regular websites loaded in browser tabs, where they have the same access to the page as any JavaScript, that is part of it, but can also communicate via messages with the code running in the background context.
- All content scripts are _src/content-scripts_, as they are really isolated and cannot directly communicate with any other objects.
