A `*.crystalproj` project in Crystal can sometimes be opened in a **read-only mode**.

### How does a read-only project behave differently?

Crystal will never attempt to modify a read-only project. Any attempt to download new URLs or perform other modifications to a read-only project will fail with an error message (in the GUI) or with a `ProjectReadOnlyError` (in the [[shell]]). Additionally no newly-discovered URLs will be dynamically downloaded while browsing the served URLs in a read-only project.

### Why might I want to force a project to be opened as read-only, and how do I do that?

It is useful to force a project to be read-only if you finish downloading a site to it and you don't want to accidentally modify the project further in the future.

To open a project as read-only temporarily:

* When opening a project in the GUI, check the "Open as read only" checkbox:

<img width="434" alt="Screen Shot 2022-06-30 at 7 20 27 AM" src="https://user-images.githubusercontent.com/764688/176701423-b415ac4f-b2bf-4ec8-b63f-c6076fe18a41.png">

* When opening a project in the CLI, use the `--readonly` option.

To force a particular project to always open as read-only:

* On macOS, right-click the `*.crystalproj` file in Finder and choose Get Info. A file info popup will appear. Check the "Locked" checkbox in the popup. Close the popup.

<img width="377" alt="Screen Shot 2022-06-26 at 2 29 04 PM" src="https://user-images.githubusercontent.com/764688/175834634-6b3009a1-77fb-4a02-a500-dfc7e1591653.png">

* On Windows, open the `*.crystalproj` directory in Windows Explorer to reveal the contained `database.sqlite` file. Right-click the `database.sqlite` file and choose Properties. A properties popup will appear. Check the "Read Only" checkbox in the popup. Close the popup.

<img width="741" alt="Screen Shot 2022-06-26 at 2 32 36 PM" src="https://user-images.githubusercontent.com/764688/175834635-89893587-5907-4f68-bddd-bf4f0b50aa63.png">

### When is a project opened as read-only?

A project is opened as read-only iff:

* the user requests it by checking the "Open as read only" checkbox when opening a project in the GUI,
* the user requests it by providing the `--readonly` option when running Crystal from the [command-line](wiki/Command%20Line%20Interface),
* its `*.crystalproj` package is marked as Locked in macOS Finder,
* its `*.crystalproj/database.sqlite` file is marked as Locked in macOS Finder or as Read Only in Windows, or
* it resides on a read-only volume (such as a DVD, CD, or other optical disc).
