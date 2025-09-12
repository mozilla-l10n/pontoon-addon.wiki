## System requirements for developers
- Linux (macOS and WSL should also work)
- [Node.js](https://nodejs.org/) (see the `engines` section in [`package.json`](https://github.com/mozilla-l10n/pontoon-addon/blob/master/package.json) for the exact version), **or** [Podman](https://podman.io/)/[Docker](https://docs.docker.com/get-docker/)
- Make (optional, but highly recommended)

The add-on itself is of course platform independent and is available to [[all browser listed here|Installation]].

## Languages and frameworks
- [TypeScript](https://www.typescriptlang.org/) + [React](https://reactjs.org/) + [WebExtensions API](https://developer.mozilla.org/Add-ons/WebExtensions)
- CSS

## Tools

### Building the add-on
The add-on can be built locally with Make and Node.js, or in a container with Make and Podman/Docker.

- `make`/`make all`/`make all_in_container` re-installs all dependencies, runs all tests and builds the add-on.
  - Run this command the first time you clone this project, or when you suspect the project got broken.
- `make prepare`/`make prepare_in_container` re-installs all dependencies.
  - Run this command whenever there are any updated dependencies.
- `make build`/`make build_in_container` runs code style checks and builds the add-on into _./dist/<browser>/web-ext_ folders.
  - Run to build the add-on.
- `make test`/`make test_in_container` runs all tests.
  - Run to verify CI.
- `make watch`/`make watch_in_container` re-builds the add-on source code every time it changes.
  - Use for development. In Firefox about:debugging, load the add-on by selecting `dist/mozilla/src/manifest.json`.

Without Make, there are equivalent `npm run` commands, except for `make all`.

#### For extreme cases
- `git clean -fdX` cleans all extra files not tracked in the repository, including all _dist_ artifacts and _node_modules_ folders.

### GitHub Actions (CI)
- `make build_in_container && make test_in_container` is run for all PRs and also in the default repository branch. For tagged (release) commits artifacts are also uploaded to [GitHub Releases](https://github.com/mozilla-l10n/pontoon-addon/releases).

## Architecture overview
Pontoon Add-on uses WebExtension API. The general anatomy of WebExtensions is best [described on MDN](https://developer.mozilla.org/Add-ons/WebExtensions/Anatomy_of_a_WebExtension). In the Pontoon Add-on source code, individual files (and JavaScript classes) are organized into subfolders based on the related feature and context they run in.

### WebExtension contexts
All contexts of a WebExtension are defined in central [`manifest.json`](https://developer.mozilla.org/Add-ons/WebExtensions/manifest.json). You can imagine each context like a HTML website with some CSS and JS included + some extra WebExtensions API available.
#### Background page
- Scripts in the **background page** run the whole time Firefox is open and the add-on is installed and enabled. Registration of elements that are direct part of the browser UI (toolbar button, address bar button) or data updates are happening here.
#### Browser action
- **Browser action** is the popup, that opens when you click the toolbar button. All scripts live only when the popup is opened. Closing it is like closing a tab with a regular website - all scripts are terminated.
#### Page action
- **Page action** is the popup, that opens when you click the icon in the address bar. The lifespan is the same here as for the browser action.
#### Options page
- The add-on **options page** is accessible from the toolbar button context menu or via add-ons manager.
#### Content scripts
- **Content scripts** are injected into regular websites loaded in browser tabs, where they have the same access to the page as any JavaScript, that is part of it, but can also communicate via messages with the code running in the background context.
