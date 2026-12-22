# InDesign Pasteboard Cleaner

An ExtendScript for Adobe InDesign that counts the objects on the pasteboard of the active document and deletes them after you confirm.

- Video: https://youtu.be/py8SKEviq0Q
- Written guide: https://www.linguist-coder.com/2026/04/scaling-multilingual-dtp-by-detecting.html
- Claude Code on Windows: a free plugin lets Claude list the pasteboard objects of an open document (type, spread, layer, text). It does not delete them: https://www.linguist-coder.com/2026/12/claude-indesign-mcp-document-checks.html
- Claude Code on Windows: another free plugin lists the pasteboard objects and saves a copy without the ones you choose: https://github.com/linguist-coder/indesign-pasteboard-mcp

## Install

1. Download `CleanupPasteboardItems.jsx` from the [latest release](https://github.com/linguist-coder/indesign-pasteboard-cleaner/releases/latest).
2. In InDesign, open the Scripts panel (Window > Utilities > Scripts).
3. Right-click the User folder and choose Reveal in Explorer (Reveal in Finder on macOS).
4. Copy the file into that folder. It appears in the Scripts panel under User.

## Use

1. Open the document and make it the active one.
2. Double-click `CleanupPasteboardItems.jsx` in the Scripts panel.
3. The script shows `Found N pasteboard object(s). Delete them?`
   - No: nothing changes.
   - Yes: the objects are deleted and the script shows `Deleted N object(s).`
4. If no objects are found, it shows `No pasteboard objects were found.`

Work on a copy if you are not sure what is on the pasteboard. The script does not wrap the deletions in a single undo step.

## What counts as a pasteboard object

The script goes through `doc.allPageItems` and keeps an item when all three checks pass:

1. `item.parentPage` is `null`.
2. The item's parent does not have a `parentPage` property. This skips items inside a group, so a group on the pasteboard counts as one object.
3. The item's parent is not a character. This skips objects anchored in text.

What we saw in our tests:

- Rectangles, text frames, ellipses and groups on the pasteboard (first and second spreads) were counted and deleted.
- Objects on the pasteboard of a parent page (master) spread were counted and deleted too.
- A frame that overlapped the right edge of a page had that page as its `parentPage`, so it was not counted. We only tested this one case.
- Anchored objects were not counted: in a frame on the page, in overset text, in a frame on the pasteboard, and in a page frame when the object itself is positioned off the page. Deleting a pasteboard frame deletes the objects anchored in it.
- A locked object and an object on a locked layer were counted, but deleting them failed. The script reports these as `Failed to delete N object(s).` and leaves them in place.

## Tested with

Adobe InDesign 2026 (21.6) and 2027 (22.0) on Windows. Not tested on macOS.

## Changes

- **1.0.1:** Objects anchored in text are no longer counted or deleted on their own. Version 1.0.0 counted them when they were off the page. If an object was anchored in page text but positioned off the page, choosing Yes deleted it from that text. It could also delete an object anchored in a locked pasteboard frame. If you have 1.0.0, download the script again.

## Custom scripts

Need a script for your own InDesign or Illustrator task? See [Work with me](https://www.linguist-coder.com/work-with-me.html).

## License

MIT. See [LICENSE](LICENSE).
