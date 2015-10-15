## Summary

The platform feature status board is a highly visible offline-first reference app that serves Web Developers as a hub to look up the status of proposed to implemented web features. The data will be maintained on Github by the Platform and WebAPI team.

## Why

Similar projects like [Can I use](http://caniuse.com/), [MDN Compatibility Tables](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Structures/Compatibility_tables) focus only on shipping status and not standardization status. Each browser's status page has naturally more details about it's own APIs.

Make it simpler for more casual browsing and easy high-level overview but also diving deep.

## Users

**Web developers**: Learn about Mozilla's platform roadmap and standardization efforts.

- Casual browser that just want to see cross-browser status
- Experienced developers that want more details

**Platform/WebAPI team**: Maintain standards and roadmap status in one place.

## Themes/Use Cases

**Browse**: About users informing themselves about the platform status.

**Participate**: How the roadmap drives participation, build community and feature adoption.

**Maintain**: Covers Mozillians keeping the roadmap updated.

## Epics/User Stories

**Offline-first** *(Browse)*: As a user I want to access the feature list even when I am offline.

**Mobile-first** *(Browse)*: As a user I want to access the board on my various devices to look up status (Responsive for mobile/tablet/desktop display, mouse/keyboard/touch input).

**Find a single feature** *(Browse)*: As a user I want to search specific features.

**Read more** *(Browse)*: As a user I want to read more about a feature with links to the spec, announcements and documentation, caniuse and other browser feature status pages.

**Follow progress** *(Browse/Participate)*: As a user I want links to bug trackers and mailing lists to follow/participate in the discussion and development.

**Browse by release (v3)** *(Browse)*: As a user I want see new features by browser version.

**Hot Features (v2)** *(Browse)*: As a user I want see which features are hot.

**Linkable (v2)** *(Browse)*: As a user I want to share a link to a specific feature and find it in a search engine.

**Compatibility (v2)** *(Browse)*: As a user I want to see the standardization involvement/opinion and implementation status for other browsers/platforms.

**Health Check (P2)** *(Maintain)*: As a maintainer I want to see which features need attention (see *Health Check*).

### Dependencies

- Mozilla's **WebAPI** and **Platform** team & community will need to update the data as features evolve.

#### Health Check

Define process to maintain this with constantly moving standards, bugs and implementation

- Update data in sync with [Release Notes](https://www.mozilla.org/en-US/firefox/releases/)
- Sources, verify/Sync roadmap data against:
  - Sync with Trello's Platform tracking
  - Tracking bug
  - MDN compatibility tables
  - CanIUse
  - Microsoft/Chrome/Safari data

### Roadmap data

Each feature is defined by

- References/Links
  - Proposal/Spec
  - Tracking bug
  - MDN
  - Announcement/Hacks blog
  - Standards Mailing list
  - Mozilla Developer Mailing list
- Status
  - *Standardization*: `No Public Discussion`, `Working Draft`, `Editor's Draft`, `Established Standard`
  - *Enthusiasm/Implementation (per platform/browser)*: `No Public Signals`, `Not Currently Planned`, `Under Consideration`, `In Development`, `Shipped since X` (`Un-prefixed since Y`/`Un-preffed-off since Z`)

**Depth**: 1-level depth (features can have another feature as parent feature, `ES6` > [`Classes`, `…`] [Example Webkit](https://www.webkit.org/status.html#specification-ES6))
- Tree allows splitting up complex specs like `ServiceWorker`
- Chrome's guidelines for adding a new feature (doesn't track the parent relationship):
  > Would this feature ship in isolation from the other features in the spec?
  > Would we mention this feature in isolation in a Chromium blog post feature update post (eg the posts for 26, 25, 24)?

**Decided**: Data storage
- Markdown with YAML Front Matter for meta data
  - One file per feature can be categorized in folders
  - File might end up containing more meta data than content (title, summary)

## References

### See Also/Prior Art

- [MDN Compatibility Tables](https://developer.mozilla.org/en-US/docs/MDN/Contribute/Structures/Compatibility_tables)
  - [Project Development](https://wiki.mozilla.org/MDN/Projects/Development/CompatibilityTables)
- [Can I Use](http://caniuse.com/)
  - [Data on Github](https://github.com/Fyrd/caniuse)
- [Chrome Platform Status](https://www.chromestatus.com/features)
  - [FAQ](https://docs.google.com/document/d/1jrSlM4Yhae7XCJ8BuasWx71CvDEMMbSKbXwx7hoh1Co/edit?pli=1)
  - [Announcement](https://groups.google.com/a/chromium.org/d/topic/chromium-dev/E6lCV7diafU/discussion)
  - [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1UQLL1-Lvh93MnnYr3wQi8NLlCtcz_VX7R5PixUrY7NE/edit#gid=0)
- [Microsoft Edge Platform status](https://dev.modern.ie/platform/status/)
  - [Announcement](http://blogs.msdn.com/b/ie/archive/2014/05/27/launching-status-modern-ie-amp-internet-explorer-platform-priorities.aspx)
  - [Github](https://github.com/MicrosoftEdge/Status/)
- [WebKit Web Platform Status](https://www.webkit.org/status.html)