## How to release a new version of Pontoon Add-on

The release of Pontoon Add-on is semi-automated. There is a [GitHub Action](https://github.com/MikkCZ/pontoon-addon/actions/workflows/build.yml) triggered for each push/merge. It compiles the code, runs tests and prepares all packages and files. For pushed tag, it also creates a new [GitHub Release](https://github.com/MikkCZ/pontoon-addon/releases) with the artifacts for respective extension stores.

These are all the steps you need to follow for a new release:

1. In the main branch, update the `"version"` field in [`src/manifest.json`](https://github.com/MikkCZ/pontoon-addon/blob/master/src/manifest.json). Increase the patch version for bug fixes and small changes, minor version for new features and major version for big changes potentially affecting the existing functionality.
    - NOTE: If you increase the major version, after upgrade the Pontoon Add-on tour will open. Ensure are resources there are up to date with the newly added features.
1. Commit the version change alone.
    ```bash
    git add src/manifest.json
    git commit -m "Bump to vX.Y.Z"
    ```
    The message may vary, but should be clear that it's a new version release.
1. Create a git tag with the same version.
    ```bash
    git tag vX.Y.Z
    ```
1. Push both the commit and the tag.
    ```bash
    git push && git push --tags
    ```
1. Now wait for the build to finish and three artifacts to appear for the new release in [GitHub releases](https://github.com/MikkCZ/pontoon-addon/releases) list.
    - `pontoon_add-on-vX.Y.Z-chrome.zip`
    - `pontoon_add-on-vX.Y.Z-mozilla.zip`
    - `privacy-policy-vX.Y.Z.html`

    There will also be the source codes in ZIP and TAR.GZ archives, which are interchangeable.
1. Use the artifacts for upload to the respective stores.
    - *AMO (addons.mozilla.org)*: Follow [this link](https://addons.mozilla.org/developers/addon/pontoon-tools/versions) to upload `pontoon_add-on-vX.Y.Z-mozilla.zip` as the newly released extension. In a later step you will be asked to provide an archive with the source codes as well. If the privacy policy has been updated, copy the content of `privacy-policy-vX.Y.Z.html` to the [following page](https://addons.mozilla.org/developers/addon/pontoon-tools/ownership).
    - *CWS (Chrome Web Store)*: In the developer dashboard, open Pontoon Add-on and from the package section upload `pontoon_add-on-vX.Y.Z-chrome.zip` as the newly released extension. Then submit the extension for review.
        - NOTE: When the package is submitted to CWS to be reviewed and published, no new version can be submitted until the previous either passed or failed the review.
1. Expect an email from AMO/CWS with results of the review. It can take from hours to days.
