For smaller items, please see the [open issue list](https://github.com/davidfstr/Crystal-Web-Archiver/issues).

### v1.3 Beta - Improve compatibility with JS-heavy & other complex sites

In particular allow download & serve of: https://newsletter.pragmaticengineer.com/

* [x] Rewrites absolute URLs in JSON (API) responses ([#48](https://github.com/davidfstr/Crystal-Web-Archiver/issues/48))
* [x] Support cookie-based authentication ([#49](https://github.com/davidfstr/Crystal-Web-Archiver/issues/49)) **(releaseworthy)**
* [x] Fix intermittent Segmentation Faults in wx during normal downloading & serving of projects ([#52](https://github.com/davidfstr/Crystal-Web-Archiver/issues/52))

Create & extend the ability to open projects as `--readonly`: **(releaseworthy)**

* [x] Auto-enter `--readonly` mode when project's `database.sqlite` is read-only
* [x] Auto-enter `--readonly` mode when project's `*.crystalproj` is read-only, especially in macOS ([#59](https://github.com/davidfstr/Crystal-Web-Archiver/issues/59))
* –––
* [x] Make it possible to open old projects using `--readonly` without needing to migrate their database schema ([#53](https://github.com/davidfstr/Crystal-Web-Archiver/issues/53))
* –––
* [x] CLI: Allow entering `--readonly` mode
* [x] CLI: Alter behavior when in `--readonly` mode:
    * Write operations will raise a ProjectReadOnlyError automatically.
* –––
* [x] GUI: Allow entering `--readonly` mode ([#55](https://github.com/davidfstr/Crystal-Web-Archiver/issues/55))
* GUI: Alter behavior when in `--readonly` mode:
    * [x] Attempting to create a new project in `--readonly` mode should immediately fail with an error dialog
    * –––
    * [x] Display lock (🔒) icon somewhere in the main project window
    * –––
    * [x] Attempting to download via the "Download" button will present an error dialog rather than [failing silently](https://github.com/davidfstr/Crystal-Web-Archiver/issues/54)
    * [x] Attempting to download via expanding a node in the tree will show a single child error node rather than [failing silently](https://github.com/davidfstr/Crystal-Web-Archiver/issues/54)
* –––
* [x] Document the "readonly" mode in general, perhaps in the [Wiki](https://github.com/davidfstr/Crystal-Web-Archiver/wiki):
    * What is it?
    * How does Crystal behave differently while in this mode?
    * How do I request this mode explicitly?
        * ...when opening a project
            * ...through the GUI
            * ...through the CLI
        * ...by default for a particular project
            * ...by setting the Locked/Read Only attribute on macOS/Windows
    * Under what circumstances does Crystal automatically enter this mode?
        * How do I know when this has happened, expecially in the GUI?

### v2.0 Final - Stable UI. Great documentation. Welcome end users & developer-contributors.

Installation Streamline:
* [ ] CLI: Support installation via pipx ([#43](https://github.com/davidfstr/Crystal-Web-Archiver/issues/43))
* [ ] (?) Linux: Support installation via .deb and .rpm packages as appropriate.

UI Stabilize:
* [ ] Redesign main window in general...
  [(#39)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/39)
* [ ] Alter items in entity tree to have distinct icons to explain themselves.
  [(#35)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/35)
* [ ] Make titles for Root URLs and Groups be optional [(#37)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/37)
    * ...and expand the "Preview Members" section of the Add Group dialog by default.

Documentation & Marketing: ⭐ (most important component of a Final release)
* [ ] Improve documentation to be suitable for a non-Beta release...
    * [ ] Add tutorials!
    * [ ] README: Add sizzle video showing how to download various sites
        * ⎋ See the "Sizzle Video Script (Draft)" section in "TODO-2021.txt" on Cathode.
    * [ ] README: Provide more info about how Crystal's downloaded sites are in a "file format suitable for archival". Suggest expand on the existing bullet with that text in the current README.
* [ ] Document .crystalproj package format, and anything else that a digital archivist would care about

Legal:
* [ ] Add license that allows others to distribute widely but NOT to sell commercially. Source-Available Shareware. ([#16](https://github.com/davidfstr/Crystal-Web-Archiver/issues/16))
* [ ] (?) Donation prompt ([#15](https://github.com/davidfstr/Crystal-Web-Archiver/issues/15))
    * Consider NOT inserting a Donation prompt now, in favor of:
        * In the About Box, mention ability to contribute:
            * > If you find this software useful consider making a donation to the [core contributors] (LINK to GitHub Sponsor page).
        * When a contribution-required feature (like export/distribution or distributed crawling) is introduced, bring up a prompt when a non-contributing user attempts to use the contribution-required feature

Quality (recommended):
* Automated test coverage:
    * [ ] Test: UI: All core functions (Download, Serve) ([#24](https://github.com/davidfstr/Crystal-Web-Archiver/issues/24))
    * [ ] Test: CLI (& Shell) ([#64](https://github.com/davidfstr/Crystal-Web-Archiver/issues/64))
    * [x] Continuous integration, likely via GitHub Actions
* [ ] (??) Auto-updater for native binaries ([#17](https://github.com/davidfstr/Crystal-Web-Archiver/issues/17))
    * Enables updates to be distributed to those who have downloaded Crystal and continue to use it.

Bonus: 👈 (candidate to roll into earlier releases incrementally)
* Per-request delay enhancements:
    * [ ] Alter fixed 1-second delay between requests to include random jitter of 200ms or so.
        * (Huck agrees.)
    * [ ] Consider allow per-request delay to be *increased* from the default or otherwise restricting bandwidth usage *more* than the default.

### v2.1+ (Speculative)

Any of the following items individually are major enough to warrant a release on their own ([**releaseworthy**](https://github.com/davidfstr/Crystal-Web-Archiver/issues?q=is%3Aopen+is%3Aissue+label%3Areleaseworthy)):

* [ ] Support rewriting URLs on the *frontend* in JavaScript, which is necessary to archive more-modern sites that load many resources using JavaScript that cannot be fully statically analyzed to extract URLs in advance. 🧠 ([#8](https://github.com/davidfstr/Crystal-Web-Archiver/issues/8))
* [ ] Better-support multiple resource revisions, allowing multiple versions of a site to be crawled over time.
    * 💬 We already support multiple resource revisions in general, preferring the most-recently crawled version
      with an authenticated cookie header if available.

---

### vFuture+0 Commercial - Export/distribution of downloaded sites

...as an advanced contribution-required feature

* [ ] Support export of downloaded site to plain files that can be deployed to a static file server, either to a custom domain (best) or to a subdirectory within an existing domain (worse, because some URLs may not be as straightforward to rewrite). [(#41)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/41)
    * Does round out final piece of end-to-end preservation lifecycle: capture, retain, & **share**
    * Does enable removing real xkcd from quickstart instructions. (See next bullet.)

Separate from the release of Crystal itself:
* [ ] Do use the export feature to export & host various notable sites I've archived that have fallen off the internet:
    * [ ] TMFFA -> tmffa.daarchive.net [(#60)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/60)
    * [ ] PRFI -> rakhal.daarchive.net [(#61)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/61)
    * [ ] (??) Apple Support Area -> ???.daarchive.net
        * ⚖️ Has special legal considerations: Would Apple disapprove of distributing the old files from this area?
    * –––
    * [ ] xkcd -> xkcd.daarchive.net
        * 🎗 Needs special robots.txt to prevent indexing, because original site still online
    * [ ] (??) OtakuWorld + The Big KiSS Page + Jenniverse -> (multiple!)
        * 🎗 Needs special robots.txt to prevent indexing, because original site still online
        * –––
        * -> *.otakuworld.daarchive.net
        * -> jenniverse.daarchive.net
        * -> *.unicornjelly.daarchive.net
        * -> pasteldefender.daarchive.net
        * -> transsexual.daarchive.net
        * -> kamishibai.daarchive.net

### vFuture+1 Commerical - Support distributed crawling

...as an advanced contribution-required feature

* [ ] Distributed web crawling: Separate out crawling logic such that a centralized "orchestrator" can direct a remote fleet of "crawlers" to quickly capture a large domain that is scheduled to fall off the public internet soon (ex: Geocities, DeviantArt Portfolios, etc).

---

### vFuture Misc

* [ ] Alter quickstart to use a *mirrored* copy of xkcd as an example, rather than the real xkcd.
    * Does reduce bandwidth load on real xkcd.
    * Does prevent instructions from breaking.
    * But does require ability to easily export sites in format amenable to hosting on GitHub Pages.