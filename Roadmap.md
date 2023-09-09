For smaller items, please see the [open issue list](https://github.com/davidfstr/Crystal-Web-Archiver/issues).

### v2.0 Final - Welcome early adopters & developer-contributors: Good first-run experience. Good documentation. Stable UI.

Entice to install:
* [ ] README: Add intro/sizzle video showing how to download various sites ([#140](https://github.com/davidfstr/Crystal-Web-Archiver/issues/140))
    * Alter quickstart to use a *mirrored* copy of xkcd as an example, rather than the real xkcd.
        * Does reduce bandwidth load on real xkcd.
        * Does prevent instructions from breaking.
        * But does require ability to easily export sites in format amenable to hosting on GitHub Pages.
* [ ] README: Provide more info about how Crystal's downloaded sites are in a "file format suitable for archival". Suggest expand on the existing bullet with that text in the current README. (NEEDS ISSUE)
    * [ ] Document .crystalproj package format, and anything else that a digital archivist would care about (NEEDS ISSUE)

Easy to install for early adopters, on Linux:
* [ ] Add Fedora to CI ([#93](https://github.com/davidfstr/Crystal-Web-Archiver/issues/93))
* Build a Linux binary OR find another way to avoid a lengthy compile step
    * Choose 1 of:
        * [ ] Build a manylinux wheel of wxPython
            * Last attempt was in Aug 2022 on [this thread](https://discuss.wxpython.org/t/linux-wheels-with-manylinux2010/34167/19), [this PR](https://github.com/wxWidgets/Phoenix/pull/2231), and this [set of wheel files](https://extras.wxpython.org/wxPython4/extras/manylinux-test/)
            * [wxPython's download page](https://wxpython.org/pages/downloads/) also mentions the last attempt to make a manylinux wheel:
                * > Unfortunately, attempts to pound the wxPython peg into the manylinux1 hole have not been very successful. Maybe manylinux2 will be a better fit.
        * Build Linux binaries, but don't distribute them in official repos yet:
            * [ ] Ubuntu/Debian .deb ([related to #90](https://github.com/davidfstr/Crystal-Web-Archiver/issues/90))
            * [ ] Red Hat/Fedora .rpm ([related to #91](https://github.com/davidfstr/Crystal-Web-Archiver/issues/91))

Easy to install for early adopter developers, on macOS and Windows:
* Source install steps work on all platforms:
    * [x] Fix pipx install on macOS to not fail ([#96](https://github.com/davidfstr/Crystal-Web-Archiver/issues/96))
    * [ ] Verify pipx install on Windows works (NEEDS ISSUE)
    * [ ] Fix pipx install on Linux to not take 10+ minutes (NEEDS ISSUE)
        * See the "avoid a lengthy compile step" item elsewhere in this roadmap

Stabilize open experience from Finder/Explorer/Nautilus:
* [ ] Make it easy to double-click a .crystalproj on Windows/Linux to open it ([#123](https://github.com/davidfstr/Crystal-Web-Archiver/issues/123))
* [ ] Self-viewable projects // Include copy of the latest Crystal binary in every .crystalproj ([#131](https://github.com/davidfstr/Crystal-Web-Archiver/issues/132))
* [ ] Include README inside .crystalproj explaining what it is and how to access its contents ([#122](https://github.com/davidfstr/Crystal-Web-Archiver/issues/122))

Harder to make mistakes. Easier to correct mistakes.
* [ ] Add URL: Accept common types of loosely formatted URLs like "xkcd.com" (which rounds to "https://xkcd.com/") (NEEDS ISSUE)
* [ ] Add URL: Default to "https://" rather than "http://". Ideally as a placeholder rather than as regular text. (NEEDS ISSUE)
* [ ] Add URL: Encourage use of Default URL Prefix when adding root URL ([#46](https://github.com/davidfstr/Crystal-Web-Archiver/issues/46))
    * Avoids various serving errors on more modern websites
* [ ] Edit URL/Group: Allow edit of Root URLs and Groups after creation ([#98](https://github.com/davidfstr/Crystal-Web-Archiver/issues/98))
    * Allows user to correct a mistake when defining an URL or Group
* [ ] Edit URL: Right-Click non-URL: Still shows a contextual menu ([#94](https://github.com/davidfstr/Crystal-Web-Archiver/issues/94))
* [ ] Add URL/Group: Make titles for Root URLs and Groups be optional ([#37](https://github.com/davidfstr/Crystal-Web-Archiver/issues/37))
* [ ] Add URL/Group: (Bonus) Wider and adjustable "Add Root URL" and "Add Group" dialogs [(#38)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/38)

Legal:
* [ ] Add license that allows others to distribute widely but NOT to sell commercially. Source-Available Shareware. ([#16](https://github.com/davidfstr/Crystal-Web-Archiver/issues/16))
* [ ] Provide way for early adopters to contribute to development financially ([#147](https://github.com/davidfstr/Crystal-Web-Archiver/issues/147))

Hangnails:
* [ ] Add ⚓ and 📁 icons everywhere that URLs and Groups mentioned in UI ([#138](https://github.com/davidfstr/Crystal-Web-Archiver/issues/138))

### v3.0 - Welcome end users: Great first-run experience. Great documentation.

Branding during README:
* [ ] Branding: Consider changing name from "Crystal Web Archiver" to "Crystal" ([#158](https://github.com/davidfstr/Crystal-Web-Archiver/issues/158))
* [ ] Branding: Change PyPI package name from "crystal-web" to "crystal" ([#159](https://github.com/davidfstr/Crystal-Web-Archiver/issues/159))

Easy to install for end users:
* Binary install steps work on all platforms:
    * [ ] Can open Crystal binary on macOS, without special security bypass ([#20](https://github.com/davidfstr/Crystal-Web-Archiver/issues/20))
        * 💰 Requires an Apple Developer ID certificate ($99/year)
    * [ ] Can open Crystal binary installer on Windows, without a publisher warning ([#144](https://github.com/davidfstr/Crystal-Web-Archiver/issues/144))
        * 💰 Probably requires some kind of paid certificate from Microsoft
* —
* Easy to install/run on Mac, from disk image:
    * [ ] Mac Installation: Streamline process to install Crystal to Applications folder ([#156](https://github.com/davidfstr/Crystal-Web-Archiver/issues/156))
* Easy to install/run on Windows, from installer:
    * [ ] Windows Installer: Offer to open Crystal after install. Offer to add desktop shortcut. ([#155](https://github.com/davidfstr/Crystal-Web-Archiver/issues/155))
* —
* Easy to run on Mac, from Mac App Store:
    * [ ] Build/submit .app for Mac App Store (with M1 support too) ([#42](https://github.com/davidfstr/Crystal-Web-Archiver/issues/42))
        * 💰 Requires an Apple Developer ID certificate ($99/year)
* Easy to run on Windows, from Windows App Store:
    * [#] Investigate localization steps to make Crystal feel more like a native Windows app, if any...
    * [ ] Submit .exe to Windows App Store (NEEDS ISSUE)
        * 💰 Probably requires some kind of paid certificate from Microsoft
* Easy to run on Linux, from local package managers:
    * [ ] Submit .deb to Debian (& Ubuntu) package repository ([#90](https://github.com/davidfstr/Crystal-Web-Archiver/issues/90))
    * [ ] Submit .rpm to Fedora (& Red Hat) package repository ([#91](https://github.com/davidfstr/Crystal-Web-Archiver/issues/91))

Branding during first run:
* [ ] Better start dialog/window ([#113](https://github.com/davidfstr/Crystal-Web-Archiver/issues/113))
    * Show Crystal logo and icon in first dialog
* [ ] Main Window: Improve Crystal branding in lower-left corner ([#99](https://github.com/davidfstr/Crystal-Web-Archiver/issues/99))
* Icons:
    * [x] Main Window: Add icon for Crystal that appears in top-left corner, for Windows ([#151](https://github.com/davidfstr/Crystal-Web-Archiver/issues/151))
    * [ ] Main Window: Add dock icon/title and activity icon/title, for Linux ([#152](https://github.com/davidfstr/Crystal-Web-Archiver/issues/152))
    * [ ] Main Window: Only show file extension if shown in Finder, for macOS ([#160](https://github.com/davidfstr/Crystal-Web-Archiver/issues/151))
    * [#] Main Window: Use same dock icon when run from source as when run from .app or .exe, for macOS and Windows ([#153](https://github.com/davidfstr/Crystal-Web-Archiver/issues/153))

Easy to create first project:
* [ ] Support untitled projects ([#102](https://github.com/davidfstr/Crystal-Web-Archiver/issues/102))
    * Eliminate requirement to name & save a project early
* [ ] Launch: Long delay opening the Save/Load dialog ([#148](https://github.com/davidfstr/Crystal-Web-Archiver/issues/148))

Easy to create first URL:
* One/both of:
    * [ ] Main Window: Add section headers ([#97](https://github.com/davidfstr/Crystal-Web-Archiver/issues/97))
    * [ ] Main Window: Add empty state for top pane ("URLs and Groups") ([#137](https://github.com/davidfstr/Crystal-Web-Archiver/issues/137))

Easy to create first group:
* [ ] Add Group: Warn when trying to create group using pattern with no wildcards ([#77](https://github.com/davidfstr/Crystal-Web-Archiver/issues/77))

Easy to serve first URL:
* [ ] View: Long delay opening web browser ([#149](https://github.com/davidfstr/Crystal-Web-Archiver/issues/149))
* [ ] Log Drawer: Animate open/close ([#134](https://github.com/davidfstr/Crystal-Web-Archiver/issues/134))
    * Strengthen mental association between pressing View and the Log Drawer that appears

Easy/possible to export:
* [ ] Support export of project to filesystem (NEEDS ISSUE)
    * A user asked about this in [#119](https://github.com/davidfstr/Crystal-Web-Archiver/issues/119)
* [ ] Support export of project to static file server (like GitHub Pages) ([#41](https://github.com/davidfstr/Crystal-Web-Archiver/issues/41))

Easy to quit:
* [ ] Respond to Quit event from OS correctly ([#150](https://github.com/davidfstr/Crystal-Web-Archiver/issues/150))

Quality:
* Automated test coverage of core workflows:
    * Download Site Requiring Login: 
        * [ ] test_can_download_and_serve_a_site_requiring_cookie_authentication ([related to #68](https://github.com/davidfstr/Crystal-Web-Archiver/issues/68))
    * ... (probably more core workflows missing test coverage)

### vFuture+0 Open Source - Other features

Any of the following items individually are major enough to warrant a release on their own ([**releaseworthy**](https://github.com/davidfstr/Crystal-Web-Archiver/issues?q=is%3Aopen+is%3Aissue+label%3Areleaseworthy)):

* [ ] Support dynamic download of site entirely through browser ([#69](https://github.com/davidfstr/Crystal-Web-Archiver/issues/69))
* [ ] Support rewriting URLs on the *frontend* in JavaScript, which is necessary to archive more-modern sites that load many resources using JavaScript that cannot be fully statically analyzed to extract URLs in advance. 🧠 ([#8](https://github.com/davidfstr/Crystal-Web-Archiver/issues/8))

### vFuture+0 Commercial - Export/distribution of downloaded sites

...as an advanced contribution-required feature

* [ ] Support export of downloaded site to plain files that can be deployed to a static file server, either to a custom domain (best) or to a subdirectory within an existing domain (worse, because some URLs may not be as straightforward to rewrite). [(#41)](https://github.com/davidfstr/Crystal-Web-Archiver/issues/41)
    * Does round out final piece of end-to-end preservation lifecycle: capture, retain, & **share**
    * Does enable removing real xkcd from quickstart instructions.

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
