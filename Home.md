#Usage

Include the library.
```
#include <CGdipSnapshot>
```

Create a Snapshot Object.
```
snap := new CGdipSnapshot(500,400,10,10)
```

Take a Snapshot.
```
snap.TakeSnapshot()
```

Retrieve colour of pixel in Snapshot.
```
snap.PixelGetColor(505,405)
```

---
#Command Reference

###TakeSnapshot()
Takes a snapshot.
```
Example:
snap.TakeSnaphot()
```
The Snapshot can be queried with the various commands provided, or can be accessed directly via `snap.pBitmap`

###ShowSnapshot(hwnd)
Show the Snapshot in the specified HWND - This allows you to show a Snapshot in your AHK GUI.

Create a regular AHK Text Box GUI item like so (The `0xE` and `hwndSnapshotPreview` bits are significant in this example):
```
Gui, Add, Text, 0xE x5 y5 w200 h200 hwndSnapshotPreview
Gui, Show
```
This places the HWND of the text box in the variable `SnapshotPreview`.
Then `ShowSnapshot(SnapshotPreview)` to show the snapshot in place of the Text Box.

