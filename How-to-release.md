## How to release a new version of Pontoon Add-on

The release of Pontoon Add-on is semi-automated, and here are all the steps you need to follow for a new release:

1. Run the [Release workflow](https://github.com/MikkCZ/pontoon-addon/actions/workflows/release.yml).

    Select to bump the _patch_ version component for bug fixes and small changes, _minor_ version for new features, and _major_ version for big changes potentially affecting the existing functionality.

    If you increase the _major_ version, after upgrade the Pontoon Add-on tour will open for all users. For _major_ version updates, always make sure that all resources in the Pontoon Add-on tour are up to date with the newly added features.

1. When the job successfully finishes, open the [GitHub release](https://github.com/MikkCZ/pontoon-addon/releases) that it created.

1. Upload the assets from the release to the respective stores:
    - *AMO (addons.mozilla.org)*: Upload `pontoon_add-on-X.Y.Z-mozilla.zip` [here as a new version](https://addons.mozilla.org/developers/addon/pontoon-tools/versions). In a later step also upload the source codes (the ZIP and TAR.GZ archives are interchangeable). If the privacy policy was updated, copy the content of `privacy-policy-X.Y.Z.html` to the [following page](https://addons.mozilla.org/developers/addon/pontoon-tools/ownership) as well.
    - *CWS (Chrome Web Store)*: In the developer dashboard, open Pontoon Add-on and upload `pontoon_add-on-X.Y.Z-chromium.zip` to the package section. Then submit the extension for review.
        - NOTE: When the package is submitted to CWS to be reviewed and published, no new versions can be submitted until the previous either passed or failed the review.

1. Expect an email from AMO/CWS with results of the review. It can take from hours to days.

## Details about the process

### What does the Release workflow do

When you run the workflow, the running job will:

  - verify it runs against the repository default branch
    - NOTE: This automated release is only intended from the default branch. If you attempt it from any other branch, there is a check in the workflow to prevent it from running.
  - create a new commit in the repository updating the version, and a corresponding tag
  - build and test the add-on
  - create a GitHub release with packaged add-on files