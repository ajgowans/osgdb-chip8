# Obscure Systems Games DB for MiSTer - CHIP-8 and SuperChip

**Public testing release.** Game files are hosted in the OSGDB Internet Archive item and installed through MiSTer Downloader.

559 unique program files for the [official MiSTer CHIP-8 core](https://github.com/MiSTer-devel/Chip8_MiSTer), including standard CHIP-8 and SuperChip games, demos, programs and tests. This pack starts from the source repository's ROMs, merges compatible files from the existing COSMAC VIP / RCA Studio II collections and adds standard-compatible public-domain titles from [chip8Archive](https://github.com/JohnEarnest/chip8Archive). SHA-1 duplicates are removed; SuperChip `.sc8` source files retain their bytes under `.ch8`, the extension the dedicated core accepts. The loader uses address `0x200` in 4 KiB RAM, so images larger than 3,584 bytes and known unsupported CHIP-8X, MegaChip, XO-CHIP, hybrids, alternative display, machine-specific and extended-memory variants are held. The [CHIP-8 metadata database](https://github.com/chip-8/chip-8-database) supplies known platform and quirk annotations. The fixed core has mixed CHIP-8 and SuperChip instruction quirks, so the candidates still require gameplay testing.

### Installation

```ini
[ajgowans/osgdb-chip8]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-chip8/db/db.json.zip
```
