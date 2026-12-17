# Changes

What changed in Motiv from version to version. Deutsche Fassung: [CHANGELOG.md](CHANGELOG.md).

## Unreleased

### Improved

**Default app on macOS 15.** macOS 15 does not allow apps from the App Store to make themselves the default app. Instead of a button that has no effect there, the settings now describe how to do it in the Finder.

## 1.1.3 – 1 December 2026

### New

**Dragging images.** Selected images in the overview and the image displayed in the single image view can be dragged to the Finder or into other apps. The Finder copies or moves them as usual; if they are moved, Motiv reads the folder again. In the single image view this works while the whole image is visible; otherwise dragging still moves the visible area.

### Improved

**Copying with ⌘C.** A single copied image can now also be pasted right into apps such as Mail, Messages, or Pages, not only as a file in the Finder.

## 1.1.2 – 26 November 2026

### New

**Granting folder access by keyboard.** If you opened a single image from the Finder, ⇧⌘O grants access to its folder, and ⌃⌥⌘O grants it only until Motiv quits. Both commands are also in the “File” menu.

**To the overview after granting access.** A new setting makes Motiv switch to the overview after you grant access to a folder, with the open image marked. Otherwise Motiv stays on the image, as before.

### Improved

**Settings in tabs.** The settings are divided into “General”, “View”, and “Slideshow”, and so also fit on small screens.

**Larger images on MacBooks with a notch.** In “Just the image” and in the slideshow, the image now starts right below the notch. Before, the space of the hidden toolbar below it was left empty as well. Thanks to Marcus for pointing it out.

## 1.1.1 – 4 November 2026

### Fixed

**Scroll bars in the slideshow.** On a MacBook with a notch, the slideshow and “Just the image” showed a scroll bar on the right, and with wide images at the bottom as well, although the image was fitted to the window. In full screen the image now stays below the notch, and scroll bars no longer appear there at all. Thanks to Marcus for pointing it out.

## 1.1 – 26 October 2026

### New

**Slideshow.** In the overview, the space bar starts a slideshow, as does “View → Slideshow” (⇧⌘F). If several images are selected, it displays exactly those, otherwise all images in the folder from the marked one on; videos are left out. The images fill the screen and change with a transition of your choice: dissolve (by default), push, wipe, clock wipe as in Star Wars, iris, or none. The space bar pauses and resumes, the arrow keys page through the images, and Esc returns to the overview. In Settings you choose how long each image stays (2 to 10 seconds, 4 by default) and whether the slideshow starts over, stops, or returns to the overview after the last image. Thanks to Marcus for the idea.

### Improved

**Accent colour of its own.** Motiv now has an accent colour of its own, the petrol of its icon. If the accent colour “Multicolour” is chosen in System Settings under “Appearance”, buttons, switches, and selections in Motiv take on this colour; with any other choice, the system's colour stays.

### Fixed

**Black thumbnails.** On some Macs, Motiv displayed the thumbnails of photos from Apple’s Camera app as black areas, while the single image view was correct. Motiv now always draws thumbnails as ordinary images without HDR information.

**Full screen.** In “Just the image” and in the slideshow, the image now reaches the top edge of the screen; before, a grey strip for the hidden title bar remained there.

## 1.0.1 – 14 October 2026

### New

**Printing.** “File → Print…” (⌘P) prints the image displayed or all selected images, each on a page of its own. In the single image view the image is printed rotated and flipped as you see it; for wide images landscape is preselected. “File → Page Setup…” (⇧⌘P) sets paper and orientation. Motiv does not print videos or blurred sensitive images.

**Print options.** A “Motiv” section in the print dialog rotates images automatically to suit the paper if you like, and offers actual size according to the image’s resolution, “Shrink large images”, and “Scale to paper size”. Motiv remembers your choice for the next print. To get a PDF, use “PDF → Open in Preview”, because Motiv itself does not write any files.

### Improved

**Tips.** If the prices cannot be loaded from the App Store at the moment, the “Support Motiv” window now says so and offers “Try Again”.

**Manual.** The manual describes printing, and the last line of longer paragraphs is no longer cut off.

## 1.0 – 7 October 2026

First release.
