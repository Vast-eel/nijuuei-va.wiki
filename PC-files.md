# File structure

## ksd (scripts)
### Header
`0x4B 0x53 0x44 0x31` (KSD1)

### Opcodes (text)

| Name | Hex | Arguments | Notes  |
|  :---:  |  :---:  |  :---:  |  :---:  |
| line_set  | 0x0100  | XX (text length 1)<br>YY (text length 2) |len1 = len2 for most lines<br>len1 = (len2 - 4) for  lines with PIS tags|
| name_set  | 0x0200  | XX (text length) ||
| name_clear | 0x0300 |||
| pis_set | 0x0400 | XX (number in Nijuuei.kpd)<br>YY (slot) |Syntax in a line: <YY,example>
| nvl_line_clear | 0x0500 | | Clears all text on the screen in NVL mode
| jump_choice | 0x0600 | XXXX (offset)<br>YY (choice text length) | ofs =  in file to jump to<br>len = length of choice text
| jump_auto | 0x0700 | XXXX (offset) | Jump automatically if specific conditions are cleared?
| nvl_on | 0x0800 |||
| adv_on | 0x0900 |||
| ksd_set | 0x0A00 | XX (file name length) ||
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
| kgd_layer1_set | 0x0E00 | XX (slot)<br>YY (file name length) |
| kgd_layer1_display | 0x0F00 | |
| kgd_layer1_blackout | 0x1000 | |
| kgd_layer1_clear | 0x1100 | XX (slot) |
| kgd_layer1_fadein | 0x1200 | |

[TODO: THE REST]

### Notes
- All readable text except for the header is negated (bitwise NOT) for some reason
- Instructions using strings have them packed right next to the last argument
- ADV mode linebreaks automatically after the 23rd (24th?) character in a line, NVL linebreaks after the 48th
    - Automatically breaking a line more than once in NVL mode causes the text to get weird and offset the text shadows
    - Manual linebreaks can be done by putting in `\n` at any point in a line
- Control characters (PIS angle brackets, manual linebreaks) have to be placed at an even index in a line to work properly

## kgd (graphics)
### Header (24 bytes):
- `0x4B 0x47 0x44 0x31` (KGD1)
- `0x18 0x00 0xXX 0x00` (XX = bit depth, either 8 or 24-bit)
 - Width (4 bytes)
- Height (4 bytes)
- Unknown image size (4 bytes)
    - 0 in 24-bit images, same as the next section in 8-bit images (maybe sprite mask size or something?)
- Image size minus header size (4 bytes)

The rest of the file is image data in BRG