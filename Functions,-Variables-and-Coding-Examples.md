# Things to know.

Always remember to place a semi colon (;) at the end of your functions!

These examples assume that you have basic knowledge of Citro2D parameters, variables and functions.

If you are unsure, open main.gd and look around for references of the functions you want to use.

It is also recommended that you open a code editing software of choice (like [VSCode](https://code.visualstudio.com) or [Notepad++](https://notepad-plus-plus.org/downloads/)) to edit code, then insert said code into the current  `CitroSpriteConfig` resource that you are editing.

# C FUNCTIONS:

## Math functions:

`distance(int x1, int y1, int x2, int y2)` Returns the floating point number of the distance from x1y1 to x2y2.


## Sound functions:

Plays a wav file from `romfs:/`.

Returns int of time elapsed if used in a value setting operation. 

Sound Example -> `playWav("romfs:/snd/yourSound.wav", 1, false);` 

Music Example -> `playWav("romfs:/snd/yourMusic.wav", 2, true);` 

## Input Variables:

u32 kHeld (Keys that are detected even after the frame it was referenced.)

Example -> `if (kHeld & KEY_A) {}`

u32 kDown (Keys that are detected only on the frame it was referenced on.)

Example -> `if (kDown & KEY_A) {}`

touchPosition touch (Touchscreen touch position, can also get `x` and `y` position by using `px` and `py` respectively with the `.` access operator.)

Example -> `SELFOBJ.params.pos.x = touch.px;` or `SELFOBJ.params.pos.y = touch.py;`

Speaking of Object refencing keywords...

# Global text replacing keywords:

## Godot variable and object getting keywords:

`SELFOBJ` gets the current node the C code is attached to in the `CitroSpriteConfig` resources.

Example 1 -> `SELFOBJ.params.pos.x = 10000000000.0f;`

Example 2 -> `SELFOBJEnabled = false;` (Setting the current node's Functionality Bool)

'GROUPENABLE' gets the current node's current group, specified in the `group` variable in the `Citro2DSprite` class.

Example -> `SELFOBJEnabled = GROUPENABLE;`

# Auto generated global object related variables:

## Visibility and Functionality:

? = object you want here.

bool ?Enabled (The ? object's visibility and functionality.)

bool ?DrawingEnabled (The ? object's visibility only.)

## Visibility and Functionality Groups:

? = group you want here.

When [Creating a Project](https://github.com/Outsidetheboxgames/3DS-Game-Maker/wiki/Creating-a-Project-in-the-Editor.) you should have default groups such as `Game` in the `Global Groups` parameter and a corresponding bool in the `Global Group Defaults` set to `true` or `false`.

bool ?GroupEnabled (All the objects in this group will have their enabled parameter set to this if you have the `[3DSGameMakerFolder]/configs/hide_and_show_functions.tres` resource in the configs array!)
