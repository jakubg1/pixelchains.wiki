# Fonts
Fonts are important things in the game. You need them to describe things happening in the game, and also to let you know how big score do you have.

## Files
The game uses its own ingame fonts, located at `/font` folder. For each font, there are two same named files: one is a character set with a `.png` extension, the second is a character definition with a `.txt` extension.

### Image file
The image file contains all characters next to each other, **without any delay**. It has a transparent background with **white (RGB=255,255,255)** letters on it. This is a very important information when adding own fonts and characters!

### Text file
The text file contains characters definitions. The first line is a height offset. It's because the origin of each character is on its upper left pixel:

```
O  X
XX X
X XX
X  X
X  X
```
The O letter is the character origin.

However, some - especially diacritic - characters needs to have pixels above its origin. It's impossible to place any pixels in any image above its border, therefore we must expand the image height. To not change the font origin, a height offset is needed here:

```
E X 
 X  
    
O  X
XX X
X XX
X  X
X  X
```

The E letter is the origin if the height offset equals 0.
The O letter is the valid character offset, and it's there if the height offset equals 3.

The next row determines the first character in the image, and the following row determines its width. The next line is the next character, and so on. It's very important to put valid values; otherwise the game can display characters improperly or even crash.

## Code
Every text you see ingame is made by drawing each letter defined by font to make sentences. To gain an ability to draw texts onscreen, special variables and functions were written in the code.

### Global variables
#### `fonts`
It's the most complex (and the most important) variable when it comes to fonts. It's a dictionary of all fonts. The key is the name of the font, used in the functions. The value is another dictionary, that specifies the font data. There are 3 keys: `texture` holds the font image data. `heightOffset` is described above (it's directly read from the first line of the font text file). `characters` has a next dictionary, which is empty. **It's filled on startup of the game along with change to the `heightOffset`, see `prepareCharacterSet` function!** When it's filled, it holds all defined characters in the font as the keys. The value for each character is a next dictionary, which holds two keys: `offset` is a first pixel in the image in which the letter is, `width` is the width of the character, specified in the font text file.

Summary:
```
fonts (dict)
|-<fontName> (dict)
| |-texture (tex)
| |-heightOffset (int)
|  -characters (dict)
|   |-<character> (dict)
|   | |-offset (int)
|   |  -width (int)
|   |-...
|-...
```