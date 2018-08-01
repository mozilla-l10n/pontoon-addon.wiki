This page documents, what data Pontoon Tools add-on uses, what are their sources and what features need them.

## Data sources
With all periodically fetched HTML pages, utm_source is sent for a possibility detection of such request by Pontoon backend, as well as for any links clicked in the add-on for Analytics purposes. ([PR #76](https://github.com/MikkCZ/pontoon-tools/pull/76))

### Notifications
Displayed in the toolbar button popup, or using system notifications.
- list of notifications
  - periodical update by data in <header> from `https://pontoon.mozilla.org/notifications/`
  - on the fly update by data in <header> from any Pontoon page visited
- mark all notifications as read via AJAX call to `https://pontoon.mozilla.org/notifications/mark-all-as-read/`

### Teams information
Displayed in the toolbar button popup, or used for reporting l10n bugs on Mozilla websites.
- latest team activity from `https://pontoon.mozilla.org/teams/`
- list of Bugzilla components `https://l10n.mozilla-community.org/mozilla-l10n-query/?bugzilla=product`

### Projects information
Used to display correct project name in the context menu or page action menu on Mozilla websites.
- list of available projects from [Pontoon API](https://mozilla-pontoon.readthedocs.io/en/latest/dev/api.html)
  - NOTE: corresponding domains for web projects [is hard-coded](https://github.com/MikkCZ/pontoon-tools/issues/33)

### Options
- list of available teams from [Pontoon API](https://mozilla-pontoon.readthedocs.io/en/latest/dev/api.html)
- team of the user (actually selected homepage) from `https://pontoon.mozilla.org/settings/`

## Potential data needed for future
Except for the current data in use and mentioned above, there are some features planned, that would require to implement more APIs or even improve the features in Pontoon itself.
- [mark notifications as read individually](https://github.com/MikkCZ/pontoon-tools/issues/27)
- [notifications pinning](https://github.com/MikkCZ/pontoon-tools/issues/69)
- display team related information (style guide, team wiki page, list of bugs, info text, other resources)
- [link to repository of Mozilla websites](https://github.com/MikkCZ/pontoon-tools/issues/48)
- [list resources for Mozilla websites](https://github.com/MikkCZ/pontoon-tools/issues/48)
- [display more information for Mozilla websites](https://github.com/MikkCZ/pontoon-tools/issues/48)
