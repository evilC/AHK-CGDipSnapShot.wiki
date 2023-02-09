# Usage

## Quickstart
Include the library.
```
#include <CGdipSnapshot>
```

Create a Snapshot Object at Screen coordinates `500,400` and of size `10x10`
```
snap := new CGdipSnapshot(500,400,10,10)
```

Take a Snapshot.
```
snap.TakeSnapshot()
```

Retrieve the Hex value of a pixel in the Snapshot (**Screen** coordinates)
```
snap.PixelScreen[505,405].rgb
= 0xFF0000
```

Retrieve the (Decimal) Red value of a pixel in the Snapshot (**Screen** coordinates)
```
snap.PixelScreen[505,405].r
= 255
```

Retrieve the (Decimal) Red value of a pixel in the Snapshot (**Snapshot** coordinates)
```
snap.PixelSnap[5,5].r
= 255
```

Note that with a Snapshot starting at `500,400`, the Screen coordinate `505,405` and the Snapshot coordinate `5,5` refer to the *same pixel*.  

* * *

# Reference

## Instantiating the class
### myobj := new CGdipSnapshot(x,y,width,height)
Creates a new snapshot object.
```
x:			The x coordinate of the top left of the Snapshot
y:			The y coordinate of the top left of the Snapshot
width:		The width of the Snapshot
height:		The height of the Snapshot

Example:
snap := new CGdipSnapshot(500,400,10,10) ; a 10x10 Snapshot at 500,400
```

## Snapshots
### TakeSnapshot()
Takes a snapshot.
```
snap.TakeSnaphot()
```
The Snapshot can be queried with the various commands provided, or can be accessed directly via `snap.pBitmap`

- - -

### SetCoords(object)
Move or resize the snapshot.  
Doing this will delete any image currently held in memory.  
Only values passed in will be altered
example:
```
snap.SetCoords({x:100, w:100})
```

- - -

### GetCoords()
Retrieve the coordinates of the snapshot.
example:
```
snap.GetCoords()
= {x: 500, y: 400, w: 10, h: 10}
```
- - -
### ScreenToSnap(x, y)  
Converts Screen coords to SnapShot coords for a given pixel

- - -

### SnapToScreen(x, y)  
Converts SnapShot coords to Screen coords for a given pixel
- - -

### Coords
This is not a function but an array.
Can be used to Get or Set individual values.
Setting values deletes the image as `SetCoords` does.
examples:
```
width := snap.Coords.w
snap.Coords.x := 100
snap.Coords.w += 10
```
- - -

### Compare(snapshot, tolerance := 20)
Compares one snapshot with another.
```
snap1.Compare(snap2)
```

- - -

### ShowSnapshot(hwnd)
Show the Snapshot in the specified `HWND` - This allows you to show a Snapshot in your AHK GUI.

Create a regular AHK Text Box GUI item like so (The `0xE` and `hwndSnapshotPreview` bits are significant in this example):
```
Gui, Add, Text, 0xE x5 y5 w200 h200 hwndSnapshotPreview
Gui, Show
```
This places the HWND of the text box in the variable `SnapshotPreview`.
Then `ShowSnapshot(SnapshotPreview)` to show the snapshot in place of the Text Box.

- - -

### SaveSnapshot(filename, quality := 100)
Saves a Snapshot to a file.
```
filename:	Path and filename to save to.   
quality: 	When using JPEG, Quality value (1-100)

Extension dictates format.   
Supported extensions: BMP, DIB, RLE, JPG, JPEG, JPE, JFIF, GIF, TIF, TIFF, PNG

Examples:
snap.SaveSnapshot("myfile.jpg")		; JPEG format, 100%
snap.SaveSnapshot("myfile.jpg", 85)	; JPEG format, 85%
snap.SaveSnapshot("myfile.png")		; PNG format
```

---

## Examining Pixels
### Color Objects

All pixel inspection and comparison functions return and operate upon Color Objects.  
#### Properties
For a Color Object `col`:
###### col.rgb = The color's Hex value (eg 0xFF0000)
###### col.r   = The color's decimal Red value (eg 255)
###### col.g   = Green value
###### col.b   = Blue value  


#### Methods:
##### Diff(col2)
Returns the difference between the Color Object and another.  
Note: There is `255` difference between `255,255,0` and `255,0,0` !
```
diff := col1.Diff(col2,50)
```
##### Compare(col2,[tol])
Compares to another Color Object, optionally with a tolerance (default 20).  
Logically the same as `if (col1.Diff(col2) < tol)`

```
if (col1.Compare(col2){
   msgbox col1 is very similar to col2
})
```
- - - 

### PixelScreen[x,y]
This is not a function, but an array of Objects that you can interact with.  
It is the primary intended method to read pixel colors, as it provides a caching mechanism that avoids unnecessary DLL calls (For example to read the color of a pixel you have already read).  
For each x/y coordinate, there are various methods and functions available.  
`x` and `y` are relative to the *Screen*, but must be inside the *Snapshot area*. If not, `-1` is returned.  
**NOTE: SNAPSHOT COORDINATES START AT 0,0 not 1,1 !!**


Examples:
```
val := snap.PixelScreen[100,00].rgb
```
```
val := snap1.PixelScreen[100,100].Compare(snap2.PixelScreen[100,100])
```

- - -

### PixelSnapshot[x,y]
Identical to PixelScreen, but `x` and `y` are relative to the `Snapshot`.  
For example:
```
snap := new CGDipSnapshot(100,100,10,10)
; These two commands refer to the same pixel
val1 := snap.PixelScreen[100,100].rgb
val2 := snap.PixelSnapshot[0,0].rgb
```

- - -

### PixelGetColor(x,y)
Gets RGB value for pixel at screen coordinates `x,y`.  
Returns -1 if coordinates are outside the Snapshot area.  
Analagous to AHK's `PixelGetColor`.  
**Warning** : It is advised you use the `PixelScreen` array instead of `PixelGetColor`.
```
x: The x (screen!) coordinate to check the colour of.
y: The y (screen!) coordinate to check the colour of.
```

- - -

### PixelSearch(col, tol)
Searches a snapshot for the presence of a certain colour.  
Analagous to AHK's `PixelSearch` command.  
`col` can either be a hex string (eg `0xFF00FF`, or a `CColor` object)
`tol` is a tolerance value, and is optional. If omitted, will default to `20`  

examples (Both do the same thing):  
```
res := snap.PixelSearch(0xFFAABB)
```
```
col := new CColor(0xFFAABB)
res := snap.PixelSearch(col)
```
Return value is an object in the form `{result: <true for colour found, false for not found>, x: <snapshot x coordinate of found pixel>, y: <snapshot y coordinate of found pixel>}`  

examples:
`{result: true, x: 100, y: 50}` - Specified colour was found at snapshot coordinate x=100, y=50  
`{result: false}` - Specified colour was not found

- - -

### SnapshotGetColor(x,y)
Gets a Color object representing the RGB value for pixel at Snapshot coordinate x,y.  
If the Snapshot starts at `100,100` then Snapshot coordinate `5,5` is equivalent to Screen coordinate `105, 105`  
**Warning** : It is advised you use the `PixelSnap` array instead of `SnapshotGetColor`.
```
x: The x coordinate within the Snapshot to check the colour of.
y: The y coordinate within the Snapshot to check the colour of.

Example:
col := snap.SnapshotGetColor(x,y)
```

* * *

## Global Functiions

### Diff(c1,c2)
Returns the difference between color objects `c1` and `c2`.
```
c1:		Colour 1. (Object Format, as output by ToRGB)
c2: 		Colour 2. (Object Format, as output by ToRGB)

Returns an object.
If {r:1, g: 1, b:1} and {r:3, g:3, b:3} were passed in as c1 and c2...
The output would be:
{r:2, b:2, g:2}

Example:
match := Diff({r:1, g: 1, b:1}, {r:3, g:3, b:3})
```

- - -

### PixelCompare(c1,c2,tolerance)
Compares `c1` and `c2` with a given tolerance (Between 0-255, like AHK's `PixelSearch`)
```
c1:		Colour 1. (Object Format, as output by ToRGB)
c2: 		Colour 2. (Object Format, as output by ToRGB)
tolerance: 	Max amount of difference allowed between c1 and c2. (0-255)

Returns 1 if c2 was within <tolerance> of c1, or 0 if not.

Example:
match := PixelCompare({r:1, g: 1, b:1}, {r:3, g:3, b:3}, 100)
```

- - -

### HexToRGB(colour)
Takes an RGB colour hex value (eg the result of a `PixelGetColor` call) that looks like `0xFF00FF` and converts it into an object of Decimal values like `{r: 255, g: 0, b: 255}`.  
**Note**: This does *not* return a Color Object, just an object that can be used to compare against one.
```
colour: RGB hex value

Example:
mycol := snap.SnapshotGetColor(1,1)
mycol := snap.ToRGB(0xFF00FF)
```

## Advanced

There is nothing stopping you from capturing multiple snapshots!
```
#include <CGdipSnapshot>
snaps := [new CGdipSnapshot(500,400,10,10), new CGdipSnapshot(500,400,10,10), new CGdipSnapshot(500,400,10,10)]

snaps[1].TakeSnapshot()
Sleep 10
snaps[2].TakeSnapshot()
Sleep 10
snaps[3].TakeSnapshot()

Snaps[1].SaveSnapshot("img1.png")
Snaps[2].SaveSnapshot("img2.png")
Snaps[3].SaveSnapshot("img3.png")
```