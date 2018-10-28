# Fonts

The game uses its own ingame fonts, located at `/font` folder. For each font, there are two same named files: one is a character set with a `.png` extension, the second is a character definition with a `.txt` extension.

The image file contains all characters next to each other, **without any delay**. It has a transparent background with **white (RGB=255,255,255)** letters on it. This is a very important information when adding own fonts and characters!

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

Going back to the characters definitions file, the next row determines the first character in the image, and the following row determines its width. The next line is the next character, and so on. It's very important to put valid values, because the game can display characters improperly or even crash.