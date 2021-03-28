Repeat forever:

* Are there any new [untriaged issues]?
    * Tag with a `type-*` tag.
    * For non-questions, elaborate until can assign `priority-*` tag.

Meanwhile, repeat forever:

* Work on some tasks scheduled for the next release.
    * See the [Roadmap](Roadmap) for major items in the next release.
    * Browse [high-priority issues] to consider slipping in one as well.
        * No high-priority issues? Consider [medium-priority issues].
    * 🎗️ Every release generally must have at least one [releaseworthy issue].
    * 🎗️ Recommend including at least one [low-priority issue] in each release to ensure they're not completely starved for attention.
* If sufficient tasks have been completed to cut a release, then actually cut a release.
    * [ ] TODO: Write wiki page RE how to cut a release

[untriaged issues]: https://github.com/davidfstr/Crystal-Web-Archiver/issues?q=is%3Aopen+is%3Aissue+-label%3Atype-bug+-label%3Atype-feature+-label%3Atype-bug+-label%3Atype-question
[high-priority issues]: https://github.com/davidfstr/Crystal-Web-Archiver/issues?q=is%3Aopen+is%3Aissue+label%3Apriority-high
[medium-priority issues]: https://github.com/davidfstr/Crystal-Web-Archiver/issues?q=is%3Aopen+is%3Aissue+label%3Apriority-medium
[releaseworthy issue]: https://github.com/davidfstr/Crystal-Web-Archiver/issues?q=is%3Aopen+is%3Aissue+label%3Areleaseworthy
[low-priority issue]: https://github.com/davidfstr/Crystal-Web-Archiver/issues?q=is%3Aopen+is%3Aissue+label%3Apriority-low