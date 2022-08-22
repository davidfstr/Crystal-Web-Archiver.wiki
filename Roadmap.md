For smaller items, please see the [open issue list](https://github.com/davidfstr/Crystal-Web-Archiver/issues).

### v1.4.0b - Can redownload URLs with fresher versions, and extend existing projects in general

* [ok] Better-support multiple resource revisions, allowing multiple versions of a site to be crawled over time.
    * 💬 We already support multiple resource revisions in general, preferring the most-recently crawled version
      with an authenticated cookie header if available.
    * [x] Support `--stale-before` CLI option
    * [x] <s>README: Document how to use `--stale-before` CLI option to redownload a newer version of a website (ex: The Pragmatic Engineer)</s>
        * No. The workflow this implies (["Manual workflow v1"](https://github.com/davidfstr/Crystal-Web-Archiver/issues/80)) is problematic:
            * It requires hard-switching a project into a "redownload everything" mode. Clumsy. Heavy-handed.
            * It requires site-specific knowledge (of _individual_ URLs that are expected to expire).
            * It requires _manually_ tracking which new URL group members were discovered (perhaps via shell inspection) so that only the "undownloaded" are manually _individually_ downloaded. Error prone. Labor intensive.
        * Wait until a _sensible_ workflow is implemented before writing a tutorial.
    * –––
    * [x] Support *efficient* retrieval and storage of updated resource revisions ([#67](https://github.com/davidfstr/Crystal-Web-Archiver/issues/67))

Quality:
* Automated test coverage:
    * [x] Continuous integration, likely via GitHub Actions
    * Test: UI: All core functions (Download, Serve) ([#24](https://github.com/davidfstr/Crystal-Web-Archiver/issues/24))
        * [x] test_can_download_and_serve_a_static_site
        * [x] test_can_download_and_serve_a_site_requiring_dynamic_url_discovery
        * [x] Investigate & fix macOS CI test runs to be reliable
    * 🛑 No more concerted quality improvements this release. A lot of time has already been spent here.

### vNext Special Items

* Finish downloading animeworld.com:
    * [ ] Send Referer HTTP header while downloading, so that can download resources from sites that authenticate by Referer

### v1.5.0b - Easy to install/run from PyPI. Basic Linux support.

Legal:
* [ ] Add license that allows others to distribute widely but NOT to sell commercially. Source-Available Shareware. ([#16](https://github.com/davidfstr/Crystal-Web-Archiver/issues/16))
* [ ] Provide way for early adopters to contribute to development financially:
    * <s>(?) Donation prompt ([#15](https://github.com/davidfstr/Crystal-Web-Archiver/issues/15))
    * Consider NOT inserting a Donation prompt now, in favor of:
        * [ ] Create personal GitHub Sponsor page for myself
        * [ ] In the About Box, mention ability to contribute:
            * > If you find this software useful consider making a donation to the [core contributors] (LINK to GitHub Sponsor page).
        * FUTURE: When a contribution-required feature (like export/distribution or distributed crawling) is introduced, bring up a prompt when a non-contributing user attempts to use the contribution-required feature

Basic Linux Support:
* [ ] Try run Crystal on Linux VM (from the CLI). Fix any major issues.
* [ ] Add a Linux CI job.
* DO NOT: Attempt to build a Linux binary

Support install from Terminal (macOS) or Command Prompt (Windows):
* [ ] Support run via `python3 -m crystal`
    * Move `main.py` to `crystal/__main__.py`
    * Recommend retain deprecated redirect of `main.py` to that new file
* [ ] Define ["console script entry point" in Poetry](https://python-poetry.org/docs/pyproject/#scripts) so that [pipx](https://pypa.github.io/pipx/) knows how to launch Crystal
* [ ] Publish to PyPI
    * 👉 Has to be done _last_ in the release!
* [ ] Ensure does actually run via pipx on macOS and Windows (after publish to PyPI) ([#43](https://github.com/davidfstr/Crystal-Web-Archiver/issues/43))

Quality:
* Automated test coverage of core workflows:
    * [ ] test_can_download_and_serve_a_site_requiring_dynamic_link_rewriting
        * Write this new test to use (the fixed version of?) the Bongo cat website
    * –– ▼ 🏆
    * [ ] Test: CLI (& Shell) ([#64](https://github.com/davidfstr/Crystal-Web-Archiver/issues/64))

### v2.0 Final - Stable UI. Great documentation. Welcome early adopters & developer-contributors.

UI Stabilize:
* [ ] Redesign main window in general...
  [(#39)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/39)
* [ ] Alter items in entity tree to have distinct icons to explain themselves.
  [(#35)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/35)
* [ ] Make titles for Root URLs and Groups be optional [(#37)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/37)
    * ...and expand the "Preview Members" section of the Add Group dialog by default.
* [ ] Wider and adjustable "Add Root URL" and "Add Group" dialogs [(#38)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/38)
* [ ] Encourage use of Default URL Prefix when adding root URL [(#46)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/46)

Documentation & Marketing: ⭐ (most important component of a Final release)
* [ ] Improve documentation to be suitable for a non-Beta release...
    * [ ] Add tutorials!
    * [ ] README: Add sizzle video showing how to download various sites
        * ⎋ See the "Sizzle Video Script (Draft)" section in "TODO-2021.txt" on Cathode.
    * [ ] README: Provide more info about how Crystal's downloaded sites are in a "file format suitable for archival". Suggest expand on the existing bullet with that text in the current README.
* [ ] Document .crystalproj package format, and anything else that a digital archivist would care about

Bonus: 👈 (candidate to roll into earlier releases incrementally)
* Per-request delay enhancements:
    * [ ] Alter fixed 1-second delay between requests to include random jitter of 200ms or so.
        * (Huck agrees.)
    * [ ] Consider allow per-request delay to be *increased* from the default or otherwise restricting bandwidth usage *more* than the default.

### v2.1 - Welcome end users

Easy to run on Mac, from Mac App Store:
* [ ] Add standard Mac application menus; Fix Command-H to hide app ([#25](https://github.com/davidfstr/Crystal-Web-Archiver/issues/25))
* [ ] Fix: Cannot open Crystal on macOS 11 by default, without overriding security settings ([#20](https://github.com/davidfstr/Crystal-Web-Archiver/issues/20))
    * 💰 Requires an Apple Developer ID certificate ($99/year)
* [ ] Build/submit .app for Mac App Store (with M1 support too) ([#42](https://github.com/davidfstr/Crystal-Web-Archiver/issues/42))

Easy to run on Windows, from Windows App Store:
* ... (need to investigate localization steps to make Crystal feel more like a native Windows app, if any)
* [ ] Build/submit .exe for Windows App Store

Easy to run on Linux, from local package managers:
* [ ] Identify with distributions and package managers to support. Ubuntu/Debian? Fedora?
* ... (investigate what steps need to be taken for each Linux package manager)

### v2.2+ (Speculative)

Any of the following items individually are major enough to warrant a release on their own ([**releaseworthy**](https://github.com/davidfstr/Crystal-Web-Archiver/issues?q=is%3Aopen+is%3Aissue+label%3Areleaseworthy)):

* [ ] Support dynamic download of site entirely through browser ([#69](https://github.com/davidfstr/Crystal-Web-Archiver/issues/69))
* [ ] Support rewriting URLs on the *frontend* in JavaScript, which is necessary to archive more-modern sites that load many resources using JavaScript that cannot be fully statically analyzed to extract URLs in advance. 🧠 ([#8](https://github.com/davidfstr/Crystal-Web-Archiver/issues/8))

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

Enhanced Linux Support:
* [ ] (?) Linux: Support installation via .deb and .rpm packages as appropriate.