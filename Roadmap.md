### v1.2.0 Final

* [ ] Improve documentation to be suitable for a non-Beta release...
    * [ ] README: Add sizzle video showing how to download various sites
        * ⎋ See the "Sizzle Video Script (Draft)" section in "TODO-2021.txt" on Cathode.
    * [ ] README: Provide more info about how Crystal's downloaded sites are in a "file format suitable for archival". Suggest expand on the existing bullet with that text in the current README.
* [ ] Auto-updater for native binaries
* [ ] Donation prompt
* [ ] Add license that allows others to distribute but NOT to sell commercially. Maybe the AGPL?
* [ ] Alter fixed 1-second delay between requests to include random jitter of 200ms or so.
* [ ] Consider allow per-request delay to be *increased* from the default or otherwise restricting bandwidth usage more than the default.
* [ ] Alter default project extension to be shorter. Is currently .crystalproj. Suggest .crystal.

### v1.3.0+ (Speculative)

Any of the following items individually are major enough to warrant a release on their own:

* [ ] Support rewriting URLs on the *frontend* in JavaScript, which is necessary to archive more-modern sites that load many resources using JavaScript that cannot be fully statically analyzed to extract URLs in advance. 🧠
* [ ] Support export of downloaded site to plain files that can be deployed to a static file server, either to a custom domain (best) or to a subdirectory within an existing domain (worse, because some URLs may not be as straightforward to rewrite).
* [ ] Support multiple resource revisions, allowing multiple versions of a site to be crawled over time.
* [ ] Distributed web crawling: Separate out crawling logic such that a centralized "orchestrator" can direct a remote fleet of "crawlers" to quickly capture a large domain that is scheduled to fall off the public internet soon (ex: Geocities, DeviantArt Portfolios, etc).
* [ ] Official Linux support. Via .deb and .rpm packages as appropriate.