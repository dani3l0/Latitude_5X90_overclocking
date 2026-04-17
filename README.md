overclocking or undervolting my damn Latitude 5290 with shittiest cooling that could be done

fuck you Dell

## Tools used

1. Download BIOS from Dell page (it will probably be an exe file)

2. Clone this repo and use the tool to extract bin images from the .exe bios update file

**https://github.com/vuquangtrong/Dell-PFS-BIOS-Assembler**

3. Then open extracted BIOS setup .bin file with (download UEFITool from releases):

**https://github.com/LongSoft/UEFITool**

4. In UEFITool, CTRL+F and search for `Overclocking Lock`

5. In results bar, **right-click** found `PE32 image` and _Extract as-is..._, this will save a section file we will read later

6. Use below tool to open section file with:

**https://github.com/LongSoft/Universal-IFR-Extractor/releases/tag/v0.3.6**

7. Dump section text and save as... text


## Modded GRUB Shell

**https://github.com/datasone/grub-mod-setup_var**

1. Disable Overclocking Lock

```
setup_var_3 0x5DC 0x00
```

2. Result codes

`0x0` means it worked
`0x8` means the setting is write-protected

3. Type `halt` and shutdown ur **LeLL** labdog



## Other changes

Pretty much all hidden settings can be changed (at least we can try xD)

go find in **section txt file** phrase **VarOffset** and next to it you'll have proper address

don't paste the one line begins with!

_kthxbye_
