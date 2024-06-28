# File structure

## ksd (scripts)
### Header
`0x4B 0x53 0x44 0x31` (KSD1)

### Opcodes (text)

| Name | Hex | Arguments | Notes  |
|  :---:  |  :---:  |  :---:  |  :---:  |
| line_set  | 0x0100  | `XX` (text length 1)*<br>`YY` (text length 2)* |len1 = len2 for most lines<br>len1 = (len2 - 4) for  lines with PIS tags|
| name_set  | 0x0200  | `XX` (text length)* ||
| name_clear | 0x0300 |||
| pis_set | 0x0400 | `XX` (number in Nijyuei.kpd)<br>`YY` (slot) |Syntax in a line: `<YY,example>`
| nvl_line_clear | 0x0500 | | Clears all text on the screen in NVL mode
| jump_choice | 0x0600 | `XXXX` (offset)**<br>`YY` (choice text length)* | 
| jump_auto | 0x0700 | `XXXX` (offset)** | Jump automatically if specific conditions are met?
| nvl_on | 0x0800 |||
| adv_on | 0x0900 |||
| ksd_set | 0x0A00 | `XX` (file name length)* ||
| ecchi_end | 0x0B00 | | Return to previous ksd file?
| game_over | 0x0C00 | | Return to title screen
| **ksd_end** | **0x0D00** | | **File footer, needed as the last command in the file**

### Opcodes (graphics)
- Layer 1 - fullscreen assets
- Layer 2 - smaller elements (island backgrounds, textbox, etc.)
- Layer 3 - character sprites
    - Aside from that one time they load a CG in 002.ksd for the fun of it

| Name | Hex | Arguments | Notes  |
|  :---:  |  :---:  |  :---:  |  :---:  |
| kgd_layer1_set | 0x0E00 | `XX` (slot)<br>`YY` (file name length)* |
| kgd_layer1_display | 0x0F00 | |
| kgd_layer1_blackout | 0x1000 | |
| kgd_layer1_clear | 0x1100 | `XX` (slot) |
| kgd_layer1_fadein | 0x1200 | |
| kgd_layer2_set | 0x1300 | `XX` (slot)<br>`YY` (file name length)* |
| kgd_layer2_display | 0x1400 | |
| kgd_layer2_clear | 0x1500 | |
| kgd_layer2_fade_unk | 0x1600 | `XX` (slot) | Not sure what this does, but it's related to the graphical effects opcodes
| kgd_layer2_fadein | 0x1700 | |
| kgd_layer3_set | 0x1800 | `XX` (slot)<br>`YY` (file name length)* |
| kgd_layer3_param | 0x1900 | `XX` (slot)<br>4 unknown 4-byte values<br>`YYYY` (width)<br>`ZZZZ` (height) | First unk value is probably horizontal offset?
| kgd_layer3_display | 0x1A00 | `XX` (slot) | |
| kgd_layer3_fadeout | 0x1B00 | `XX` (slot) | |
| kgd_layer3_clear | 0x1C00 | `XX` (slot) | |
| kgd_layer1_blit | 0x1D00 | `XX` (slot)<br>`YY` (layer 3 slot) | Update layer 1 with data from layer 3 to prevent<br>a part of the previous character sprite from staying on the screen
| kgd_layer2_blit | 0x1E00 | `XX` (slot)<br>`YY` (layer 3 slot) | See above

### Opcodes (game progression)
- Character values:
    - 0 = Sae
    - 1 = Fuurei
    - 4 = Kikyou
    - 5 = Mikoto

| Name | Hex | Arguments | Notes  |
|  :---:  |  :---:  |  :---:  |  :---:  |
| section_jump_branch1 | 0x1F00 | `XX` (label) | Jump to address previously set by jump_branch1
| section_jump_branch2 | 0x2000 | `XX` (label) | Jump to address previously set by jump_branch2
| gallery_unlock | 0x2000 | `XX` (asset) | Values bigger than 100 correspond to .ksd file names, less are CGs
| jump_branch1 | 0x2300 | `XXXX` (offset)<br>`YY` (label) | Unsure of the difference between this and the next<br>Offsets marked as # in decompiled files
| jump_branch1 | 0x2400 | `XXXX` (offset)<br>`YY` (label) | Offsets marked as ! in decompiled files
| affection_plus | 0x2500 | `XX` (character) |
| affection_minus | 0x2600 | `XX` (character) |
| affection_ecchi | 0x2700 | `XX` (character) | Only in 036.ksd for Mikoto
| route_confirm | 0x2800 | `XX` (unknown)<br>`YY` (unknown) | Only in 038.ksd<br>Not sure what this does
| jump_route_038 | 0x2900 | `XXXX` (offset)**<br>`YY` (character) | Only in 038.ksd
| jump_route_036 | 0x2B00 | `XXXX` (offset)**<br>`YY` (character)<br>`ZZZZ` (unknown, always 0?)<br>`WW` (unknown) |Only in 036.ksd
| jump_route | 0x2F00 | `XXXX` (offset)**<br>`YY` (character)<br>`ZZZZ` (unknown, always 0?)<br>`WW` (unknown) |

## Opcodes (audio)
| Name | Hex | Arguments | Notes  |
|  :---:  |  :---:  |  :---:  |  :---:  |
| music_play | 0x3000 | `XX` (track number) |
| music_stop | 0x3100 | |
| sfx_set | 0x3400 | `XX` (slot)<br>`YY` (file name length)* | `XX` = 0, 1, 2
| sfx_play | 0x3500 | `XX` (slot) | |
| sfx_loop1 | 0x3600 | `XX` (slot) | Unsure what the difference is between this and the next
| sfx_loop2 | 0x3700 | `XX` (slot) |
| sfx_stop | 0x3800 | `XX` (slot)

## Opcodes (graphical effects)
| Name | Hex | Arguments | Notes  |
|  :---:  |  :---:  |  :---:  |  :---:  |
| kgd_layer1_crossfade | 0x3900 | `XX` (slot) | Used with opcodes from the graphics section <br>to replace currently displayed slot 0 asset with another in a higher slot
| kgd_layer2_crossfade | 0x3A00 | `XX` (slot) |
| kgd_layer3_crossfade | 0x3B00 | `XX` (slot) |
| kgd_layer1_fx | 0x3C00 | `XX` (effect) | 1 = fade from black to asset<br>5 = screen shaking

## Opcodes (other)
| Name | Hex | Arguments | Notes  |
|  :---:  |  :---:  |  :---:  |  :---:  |
| fight_end | 0x3D00 | | Enables saving
| fight_start | 0x3E00 | | Disables saving, adds a timer to choices
| jump_fight_failure | 0x3F00 | `XXXX` (offset)** | Jump to address on wrong choice/timeout
| op_play | 0x4000 | |
| anim_play | 0x4100 | `XX` (file name length)* |
| ed_play | 0x4200 | |
| force_save_menu | 0x4300 | |
| wait | 0x4400 | `XXXX` (duration) |

### Notes
\* Not shown in decompiled files, automatically calculated on recompilation

\** Replaced in decompiled files with a custom jump label number, offsets marked as @

- All readable text except for the header is negated (bitwise NOT) for some reason
- Instructions using strings have them packed right next to the last argument
- ADV mode linebreaks automatically after the 23rd (24th?) character in a line, NVL linebreaks after the 48th
    - Automatically breaking a line more than once in NVL mode causes the text to get weird and offset the text shadows (see exe section)
    - Manual linebreaks can be done by putting in `\n` at any point in a line
- When using normal-width characters, control characters (PIS angle brackets, manual linebreaks) have to be placed at an even index in a line to work properly because the game reads text 2 bytes at a time
    - Fairly easily fixable by tweaking the text functions to print one character at a time and changing character spacing from 22 to 11, but this obviously breaks multibyte text displaying

## kgd (graphics)
### Header (24 bytes):
- `0x4B 0x47 0x44 0x31` (KGD1)
- `0x18 0x00 0xXX 0x00` (XX = bit depth, either 8 or 24-bit)
 - Width (4 bytes)
- Height (4 bytes)
- Unknown image size (4 bytes)
    - 0 in 24-bit images, same as the next section in 8-bit images (maybe sprite mask size or something?)
- Image size minus header size (4 bytes)

The rest of the file is image data in BRG.

## kpd (blue text phrases)
### Header:
- `0x4B 0x50 0x44 0x31` (KPD1)
- Amount of phrases in file (4 bytes, base game Nijyuei.kpd has 34 phrases)
- Total length of header (4 bytes, base game's is 144)
- Offsets of phrase titles in file (4 bytes each)

The rest of the file is composed of phrase text, each divided into title and description. Both parts are prefixed with line length (2 bytes).

# No-CD executable modifications
## Disabling the "Insert disc 2" error
[TODO: Fill this out, pretty simple stuff]

## Fixing text for Linux
Nijuuei uses MS Mincho and [CreateFontA](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-createfonta) to change its parameters. The output quality is set to DEFAULT_QUALITY.

The default appearance of the font of Windows has no antialiasing or smoothing (the equivalent of setting iQuality to DRAFT_QUALITY), while the opposite is the case for Wine on my setup (CLEARTYPE_QUALITY, presumably). This makes the font look pretty weird in NVL mode. The nocd exe explicitly sets the font quality to DRAFT_QUALITY so it's the same everywhere.

[TODO: hex addresses of changes, maybe mess with setting the font to high quality and lowering the weight?]

## Fixing automatic linebreaks
In NVL mode, the game can automatically break text in a line only once - if the text goes over the character limit a second time, it will simply keep printing offscreen. Oddly enough, text shadows wrap just fine.

Examining the executable shows that code for manual linebreaks has an additional `dword ptr [ESP + 0x1c],ECX` instruction not present for automatic linebreaks (Ghidra - 00414b51). Adding it to empty space in the executable (00426da7) and making the linebreak function jump there fixes the issue.