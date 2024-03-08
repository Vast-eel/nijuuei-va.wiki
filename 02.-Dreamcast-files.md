# File structure
## BIN (scripts)
### Opcodes
| Hex | Arguments | Notes  |
|  :---:  |  :---:  |  :---:  |
| 0xCD | XXXX (next command offset) | New line?
| 0xC9 | XXXX (index of adx file in the afs archive) | Load voice
| 0xD4 | XXXX (phrase number) | Load PIS phrase<br>Syntax: `#43example#53`<br>I'm going off memory here so this might not be accurate

### Notes
- The files are largely 1:1 content placement-wise as the PC version, just split into parts
    - The one exception to this is 045.ksd which had a bunch of text split off to 046.ksd
- Filenames:
    - TAK1, 3 characters corresponding to the original version's script, 1 character corresponding to script part
   - e.g. TAK1**021**1 = 021.ksd, part 1