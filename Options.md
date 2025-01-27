## Required

`resources` (Positional argument)

Obfuscated resource pack path.

`--output (-o)`

Deobfuscated output ZIP archive path.

## Optional

`--verbose (-v)`

Enables debug messages. Prints file names during extraction.

`--compression-level (-c)`

Sets compression level for output archive.

`--crc32-check`

Enables [CRC32](https://en.wikipedia.org/wiki/Cyclic_redundancy_check) check for files.

Not recommended for highly obfuscated resource packs, since they tend to mess up with the checksums.

`--disable-png-checksum-recalculation`

Disables [PNG chunks'](http://www.libpng.org/pub/png/spec/1.2/PNG-Chunks.html) CRC32 recalculation. Highly obfuscated resource packs mess up with their checksum, causing image viewers to discard corrupted PNG file. Program resolves this issue during extraction.

Not recommended to turn it off, unless it causes issues.

`--mismatched-hash-action {err,warn}`

Chooses an action if archive's CRC32 hash does not match with file's.

- If `err` is selected, the program will panic.
- If `warn` is chosen, the program will print an error and continue extracting files.

Default: `err`.