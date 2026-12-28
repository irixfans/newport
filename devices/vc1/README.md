# VC1 video controller (Indigo Entry graphics board)

Also looked up as: LG1 video controller, Indigo Entry VC1, LSI Logic VC1, `L1A6654`, `VC1A`, the display-ID (DID) and window-ID
generator, the Entry cursor chip.

The chip that generates video timing, the hardware cursor and the per-pixel display-mode lookup on the Indigo's Entry (LG1)
graphics board, and holds the tables for them in a small external SRAM. Software reaches it only through the REX1 chip's
`RWVC1` port, with a function selector in `CONFIGSEL` (see [REX1](../rex1/README.md#the-off-chip-ports)). The same part
number also appears on the Indigo's Express (GR2) boards; this page covers the Entry board's use only.

Grades follow [AGENTS.md](../../AGENTS.md). Sources: the IRIX 6.5 IP20 boot object `lg1.a` (member `light_init.o`, functions
`initVC1`, `vc1LoadSRAM`, `initLg1Cursor`, `lightInitInfo`; member `light.o`, functions `lightPositionCursor`,
`lightSetDisplayMode`, `light_read_displaymodes`, `light_read_scan`, `light_read_auxmapindex`), the IP20 PROMs 4.0.5D
(070-8116-004) and 4.0.5G (070-8116-005), the NetBSD sgimips `light.c` and `lightreg.h` (public driver; names and the
SYS_CTL bits), and a photograph of a board. Also the IRIX 6.5.7 source (the PROM library's LG1 init routine and the ide VC1 and VC1 SRAM tests) and the public header
`sys/lg1hw.h` (revision 1.27, from the IRIX 4.0.5F root archive; register and bit names are its). MAME's `vc1.cpp` and `light.cpp` are notes from another project: where this page
agrees with them it says so, and nothing here rests on them. Nothing was measured on a board.

## Quick answers

| Question | Answer | Grade |
|---|---|---|
| What is the VC1 SRAM entry format on Entry? | The display-ID tables: the frame table is one 16-bit big-endian pointer per screen row (768 rows, at `DID_EP`), each pointing at a line record of a 16-bit count n followed by n 16-bit entries `(x << 5) \| did`, the display ID of the pixels from x onward; a frame-table entry with bit 15 set is read back as a repeat count. Layout and packing in [display IDs](did-xmap.md#the-two-tables). The video-timing line and frame tables (SRAM 0x0000 and 0x0800) are byte strings the software loads whole; what each byte means (line type, count, sync polarity) is unknown: no shipped code interprets them and no VC1 data sheet is held. Would be settled by a VC1 data sheet. | display-ID entries established (packing) and inferred (direction of use); timing entries unknown |
| How big is the SRAM? | The X server's loader reports an overflow for any load ending above 0x8000, so 32 KiB is what software allows for; the part size itself is unknown. [SRAM layout](#sram-layout) | established (the bound); inferred (size) |
| What revision must a model report? | Window 3 register 5 with low bits 2 or more. 1 selects a different SRAM write order in the X server, 0 is skipped by the kernel. [Identity](#identity) | established (software paths) |
| How wide are the registers, and where do the cursor and mode registers sit? | Widths in the [read-back table](#read-back-widths-the-prom-and-ide-power-on-tests); cursor registers 0x20 to 0x31 on the [cursor page](cursor.md). | established |

## Identity

- Chip marking, **established** in a photograph of an LG1 board (Library `photos/sgistuff-indigo/indigo-lg1a-1001.jpg`): an LSI
  Logic package printed `L1A6654 VC1 REV B`. A second LSI Logic part beside it reads `L1A6651 LUT1 REV A` (the colour map, see
  [Bt479 and LUT1](../bt479/README.md)). Board part number `030-8077-004 REV A` is printed on the board. Photographic
  reading of printed text; the revision letters are what the photo shows, not a statement about what software reads.
- Revision as software sees it: **established** that the kernel reads a value from the chip, subtracts one and stores the
  result in the board info structure (byte 0x2a of what `lightInfo` copies out). The read is: `CONFIGSEL` 5, write 0 (address
  high); `CONFIGSEL` 4, write 5 (address low); `CONFIGSEL` 3, one microsecond, read `RWVC1`; revision = (value & 7) - 1. If the
  result is 0, `lightInit` prints a console warning and does not initialise the VC1 (`initVC1` is skipped). The diagnostic
  `lg1_vc1regs` prints "VC1 Chip Revison %d". The PROM library computes the same value (**established**, IRIX source). In the
  header's terms this is register 5, `CHIP_REVISION`, of the test register file (window 3). The value also reaches the X
  server, whose SRAM loader writes bytes in a different order when it is 0 ([errata](#errata-and-driver-workarounds)), so a
  model should return 2 to 7 in the low three bits. What value a real rev B returns: **unknown**; a read on a board would
  settle it.

## How the chip is addressed

Established. The three ports in the REX1 page (`WCLOCK`, `RWDAC`, `RWVC1`) share one three-bit selector, `CONFIGSEL`. For the
VC1 the selector value picks which of its eight windows the next `RWVC1` access uses:

| `CONFIGSEL` | Window | Established use |
|---|---|---|
| 0 | internal register file | data port; each access moves to the next byte. The VC1's own address counter (below) is set first. |
| 1 | display-mode (XMAP) table | same byte-at-a-time data port, over the mode table; 2-byte entries |
| 2 | external SRAM | data port, byte at a time, address counter increments |
| 3 | test registers, addressed by the counter: `CRC_SYNDROME` 0x00, `CRC_CONTROL` 0x03, `RAMTEST` 0x04, `CHIP_REVISION` 0x05 (names **established**, header) | only register 5 is read (the revision); no shipped code writes this window |
| 4 | address, low byte | write the low 8 bits of the 16-bit address counter |
| 5 | address, high byte | write the high 8 bits |
| 6 | SYS_CTL | one byte of chip control |
| 7 | not named | the header defines no window 7 and no shipped code selects it |

`vc1LoadSRAM` also reads the word at board offset 0x7fc after every SRAM data byte and discards it; no register is defined there, so a model must accept a read (any value) at 0x7fc without a fault. Every write stores the byte in `RWVC1` and then in its GO alias (offset + 0x800); the second store is what moves the byte to
the chip. A read writes `CONFIGSEL`, reads the GO alias (discarding the result), waits, then reads `RWVC1` (the PROM and
NetBSD agree; the kernel's colour-map reads read the GO alias directly and use its value). **Established** from every routine
named above. The 16-bit address counter is shared by windows 0, 1 and 2 and auto-increments after each data byte
(inferred: `vc1LoadSRAM` writes up to 0x600 bytes without touching the address registers between bytes; `light_read_scan`
reads 0x300 words the same way).

A qtest discriminator: write address 0x1234 through selectors 5 and 4, write three bytes through selector 2, set the address
back and read them, and check the address reads back as 0x1237 (inferred increment).

## SYS_CTL (`CONFIGSEL` 6)

One byte. Bit names and polarity are **established** from the header; the two low bits are active low.

| Bit | Name | Set means | 0x03 (first write) | 0xfc (kernel) | 0xb9 (PROM) |
|---|---|---|---|---|---|
| 0 | `VC1_INTERRUPT` | interrupt off | off | on | off |
| 1 | `VC1_VTG` | video timing generator off | off | on | on |
| 2 | `VC1_VC1` | VC1 function on; clear blanks the screen | blank | on | blank |
| 3 | `VC1_DID` | [display-ID generator](did-xmap.md) on | off | on | on |
| 4 | `VC1_CURSOR` | cursor generator on | off | on | on |
| 5 | `VC1_CURSOR_DISPLAY` | cursor shown | off | on | on |
| 6 | `VC1_GENSYNC` | genlock sync, by its name (**inferred**) | off | on | off |
| 7 | `VC1_VIDEO` | video output, by its name (**inferred**) | off | on | on |

The kernel's `initVC1` writes 3 first and 0xfc last. The PROM writes 0x03, loads its tables, then writes 0xb9, and its
blank/unblank routine (0xbfc2d430 in 4.0.5D) clears or sets bit 2 by read-modify-write. The PROM library and ide turn the
screen off and on the same way, through `VC1_VC1` alone (**established**, IRIX source). Every value software writes with the
screen on has bit 3 set, so what the chip shows with the display-ID generator off is unknown: no shipped software depends on
it.

## Internal register file (`CONFIGSEL` 0)

The 16-bit address counter is first set to the register's offset (through `CONFIGSEL` 5 and 4), then bytes are written or read
through `CONFIGSEL` 0, high byte first for 16-bit values. Offsets used by shipped software, all **established** as
offsets and values; the field names are descriptive (the shipped software gives no names), and the pairing of two
consecutive bytes as one 16-bit big-endian value is inferred from the order they are written in.

| Offset | Written by | Value at init | Reading |
|---|---|---|---|
| 0x00 (2 bytes) | `initVC1` | 0x88, 0x00 | `VID_EP`, pointer to the video timing frame table at SRAM 0x0800 ([SRAM layout](#sram-layout)), with bit 15 set. The PROM library sets bit 15 to work around a PAL timing fault of revision A (`VC1A`) parts - **established** (IRIX source) |
| 0x14 (2 bytes) | `initVC1` | 0x1d, 0x00 | `VID_ENABLE`; what the value 0x1d00 enables is **unknown**, the data sheet would settle it |
| 0x20 (2 bytes) | `initLg1Cursor` | 0x30, 0x00 | cursor glyph pointer: 0x3000 is the SRAM address `initLg1Cursor` clears, **inferred**; the X server sets 0x07, 0x00 (SRAM 0x0700), see [cursor](cursor.md) |
| 0x22 (2 bytes) | `lightPositionCursor` | x + 0x8c - x hotspot, high byte then low | cursor x position (high, low); **established** as the location and the added constant 0x8c |
| 0x24 (2 bytes) | `lightPositionCursor` | y + 0x27 - y hotspot, high then low | cursor y position; added constant 0x27 |
| 0x26 | `initLg1Cursor` | 0x00 (after 0x02, 0x40, 0x02, 0x40 written to 0x22 to 0x25) | cursor mode - inferred; field split (bank, submap, mode) on the [cursor page](cursor.md) |
| 0x40 (2 bytes) | `initVC1` | 0x40, 0x00 | display-id frame table pointer: matches `frametable` at SRAM 0x4000 - **inferred** |
| 0x42 (2 bytes) | `initVC1` | 0x46, 0x00 | end of that table: SRAM 0x4600 is the end of the 0x600-byte `frametable` - **inferred** |
| 0x44, 0x45 | `initVC1` | 0xcc, 0x04 | `DID_HOR_DIV` = 1024 / 5 and `DID_HOR_MOD` = 1024 % 5, the line width in fives (**established**, IRIX source) |
| 0x60, 0x61 | `initVC1` | 0x01, 0x01 | `BLKOUT_EVEN`, `BLKOUT_ODD`; what they blank is **unknown**, the data sheet would settle it |
| 0x62 | read by `light_read_auxmapindex` | | `AUXVIDEO_MAP`, auxiliary map index; the X server writes 0x31 ([display IDs](did-xmap.md#registers-window-0-address-counter-set-through-configsel-5-and-4)) |

The header also names registers that neither the PROM nor the kernel init writes (**established** as names; widths and use
**unknown**): `VID_LC` 0x02, `VID_SC` 0x04, `VID_TSA` 0x06, `VID_TSB` 0x07, `VID_TSC` 0x08, `VID_LP` 0x09, `VID_LS_EP` 0x0b,
`VID_LR` 0x0d, `VID_FC` 0x10, `CUR_LY` 0x28, `CUR_YC` 0x2a, `CUR_XC` 0x2c, `CUR_CC` 0x2e, `CUR_RC` 0x30, `DID_LP` 0x46,
`DID_LS_EP` 0x48, `DID_WC` 0x4a, `DID_RC` 0x4c, `DID_XL` 0x4e, `DID_XD5` 0x50, `DID_XM5` 0x51, `DID_DID` 0x52. One of them is
read: the ide VC1 test, if `VC1_VC1` is on, reads `VID_LC` as a 16-bit value until it is 16 or less before it stops the chip
(**established**, IRIX source; that it is the current scan line is **inferred** from that wait). A model that stores zeros
there passes.

The X server's different values for registers 0x40 to 0x45 and 0x60 to 0x63, the mode-word layout and how DIDs pick a colour-map bank are on [display IDs and the mode table](did-xmap.md); the cursor glyph format and colours are on [the cursor page](cursor.md).

## Read-back widths (the PROM and ide power-on tests)

Which bits of each register a working board must keep, as the shipped read-back tests expect them. **Established** as what the
software checks: read in full from the 4.0.5G PROM (070-8116-005; the test at 0xbfc06264 to 0xbfc063c8, its width lookup at
0xbfc072b0 (a chain of compares on window and offset, not a data table), the write-and-compare routine at 0xbfc07400) and from the ide diagnostic source for the board
(the ide VC1 test, functions `vc1_length` and `test_vc1_register`, **[source]**; the PROM build of the
test is `lg1_pon` in the ide REX test of the same directory). The
4.0.5D PROM runs no such test (its image has no "VC1 power on test failed" text). What the chip does with bits it does not keep
is **inferred**: both tests expect the bits above the width to read back 0 after ones were written to them, and software never
reads them otherwise.

| Offset (window 0) | Name from the shipped header | Bits kept | Expected read-back for 0x5555 / 0xaaaa |
|---|---|---|---|
| 0x00 | VID_EP | 16 | 0x5555 / 0xaaaa |
| 0x20 | CUR_EP | 16 | 0x5555 / 0xaaaa |
| 0x22 | CUR_XL | 11 | 0x555 / 0x2aa |
| 0x24 | CUR_YL | 12 | 0x555 / 0xaaa |
| 0x26 | CUR_MODE | 8 | 0x55 / 0xaa |
| 0x27 | CUR_BX | 8 | 0x55 / 0xaa |
| 0x28 | CUR_LY | 11 | 0x555 / 0x2aa |
| 0x40 | DID_EP | 16 | 0x5555 / 0xaaaa |
| 0x42 | DID_END_EP | 16 | 0x5555 / 0xaaaa |
| 0x44 | DID_HOR_DIV | 8 | 0x55 / 0xaa |
| 0x45 | DID_HOR_MOD | 3 | 0x5 / 0x2 |
| 0x60 | BLKOUT_EVEN | 8 | 0x55 / 0xaa |
| 0x61 | BLKOUT_ODD | 8 | 0x55 / 0xaa |
| 0x62 | AUXVIDEO_MAP | 8 | 0x55 / 0xaa |
| window 1, offset 0 (entry 0 of the display-mode table) | MODE_REG_0_E | 16 | 0x5555 / 0xaaaa |

How the test touches a register, so a model can pass it byte for byte: set the address counter to the offset (select 5 high byte,
select 4 low byte), select the window, write the high byte of the 16-bit pattern then the low byte (two consecutive bytes, so the
second lands at offset + 1), set the address again, select the window, and read two bytes, each with the
usual GO read then plain read, whatever the width; the second byte is compared only for a width above 8. A 16-bit register compares both bytes as one big-endian value against `pattern & ((1 << width) - 1)`;
an 11 or 12-bit register therefore keeps only bits 2:0 or 3:0 of its first (high) byte; a register of 8 bits or less compares its own byte
only, which holds the pattern's high byte (equal to the low byte for these patterns). For CUR_XL the test also writes the same two bytes at 0x24 before
reading 0x22 back. The PROM runs the list twice, with 0x5555 and 0xaaaa, in the order above; a mismatch makes the board test return failure and the System Maintenance Menu
reports "Graphics diagnostic *FAILED*" and skips the colour-map part that follows (see [the PROM's call order](../rex1/README.md#the-405g-power-on-test-code-reading-established-binary-405d-has-none)). The ide full test (`test_vc1`) adds the patterns 0 and 0xffff and every entry of window 1: 64 sixteen-bit entries,
offsets 0x00 to 0x3e (the "even" half, `MODE_REG_n_E`) and 0x40 to 0x7e (the "odd" half, `MODE_REG_n_O`), all 16 bits wide. Registers the test does not
list (0x02 to 0x14, 0x2a to 0x30, 0x46 to 0x52, 0x63 and above) have no expected width.

May the model take these as software expectations? Yes: a register file that stores each byte masked to the width above (the second byte written
at offset + 1 also being stored, since the test writes a byte there) passes the PROM test, and storing plain bytes does not (11, 12 and 3-bit rows
fail). They are what the diagnostics expect of a working board, not measured behaviour, and the patterns (0x5555, 0xaaaa, 0, 0xffff) have equal bytes, so the
8-bit rows cannot tell a byte from a masked byte. A qtest can discriminate: write 0x55 then 0x55 at
0x22 through select 0 and read one byte back, expecting 0x05; at 0x45, write 0x55 and expect 0x05; at 0x24, write 0xaa 0xaa and expect 0x0a.

After the registers, `initVC1` clears the first 0x40 bytes of the display-mode table through window 1 (address counter at 0;
see below). `initLg1Cursor` does the cursor setup: clears 0x100 bytes of SRAM at 0x3000 (the cursor glyph
area, all zero so no cursor shape), then sets registers 0x20 to 0x27 as shown.

Cursor placement, **established** from `lightPositionCursor`: it waits until `CONFIGMODE` bits 28:24 and bit 0 clear, writes
x (high then low byte) to register 0x22 and y to 0x24. When SYS_CTL (as read back) shows bit 0 set and the saved `CONFIGSEL`
is 1 or 2 (a data window selected and so possibly mid-transfer) it saves the address counter and the selector, does the
cursor update and writes the counter and selector back, the same save and restore the retrace handler does. That it is a guard
against the cursor update disturbing a window access is **inferred**; why the hazard exists is **unknown** and the data sheet
would settle it.

## SRAM layout

Established from `initVC1`, `vc1LoadSRAM` and `initLg1Cursor`. The kernel's highest address is 0x4800 + 0x8a; the X server also uses 0x0700, 0x0900 to 0x0eff and a line table at 0x2000 or 0x5000. The X server's loader prints "vc1 sram overflow" for a load that ends above 0x8000 ([loaders](#sram-loaders)), so software allows for 32 KiB and a model that holds 32 KiB serves every shipped path (**inferred** as the size; the SRAM diagnostic tests only the first 0x2000 bytes). The part size itself and what the counter does past it are **unknown**; the board schematic would settle them.

| SRAM address | Contents | Loaded from |
|---|---|---|
| 0x0000, 0x23a bytes (PROM: 0x232) | video timing line table | `vtg_ltable` in the kernel, a separate 0x232-byte table in the PROM |
| 0x0800, 0x2c bytes (PROM: 0x2a) | video timing frame table | `vtg_frtable` |
| 0x3000, 0x100 bytes | cursor glyph | zeros |
| 0x4000, 0x600 bytes | display-id frame table | generated: 0x300 pairs of 0x48, 0x00; the last pair 0x48, 0x40 |
| 0x4800, 0x8a bytes | display-id line table | `did_linetable` |

The table bytes are in [timing-tables.md](timing-tables.md). The PROM 4.0.5D and 4.0.5G carry the same PROM tables. The
kernel's and the PROM's tables are different byte strings; both are **established** as bytes. What each entry means (line type,
count, sync polarity), and the 1024 by 768 timing they encode: **unknown**. Route tried: the entries share a
repeating-record structure (header 0x0c .. 0x8c bytes then counted runs) with the Express board's table at the neighbouring
PROM address (0xbfc4cf90 starts the table the LG1 code uses; the Express boards use a table after a monitor string just
before it), but no VC1 datasheet is held and no shipped code interprets the bytes. The structure around the entries (program trailers, the frame table's three-byte records) is on [timing tables](timing-tables.md#how-the-tables-are-put-together). Next route: the Library for the LSI Logic
VC1 data sheet, then the Express VC1 headers in the techomancer `gr2` repository (a public reference, whose reading counts as
exposure for the Express family only).

### SRAM loaders

- `vc1LoadSRAM` (`lg1.a(light_init.o)` 0x440), the kernel's: takes the register base, a source buffer, an SRAM address and a byte
  count. It puts the address in the counter through selectors 5 and 4, selects window 2 and copies one byte at a time to the
  SET and GO ports, reading board offset 0x7fc after each; it returns nothing. **Established** from the byte loop at 0x480 to 0x4a0.
- `vc1LoadSRAM` (`lg1mc.so` 0x5f1f8790), the X server's: same job for 16-bit words, with three differences. A load that
  ends above 0x8000 is reported with `ErrorF` and then done anyway. The odd and even bytes are reordered when the board
  record's byte +10 (the VC1 revision) is 0. When done it parks the counter at 5, selects window 3, waits for the busy bit
  (`CONFIGMODE` bit 0) and reads the revision register once. **Established** from the unrolled loop and the overflow branch at 0x5f1f89b4.

## Display-mode (XMAP) table

Window 1 holds the per-pixel display-mode lookup: entries of two bytes, entry n at address 2 * n. **Established**:
`lightSetDisplayMode` writes address 0 (high) / 2n (low) through selectors 5 and 4, then two bytes (high, low of a 16-bit
mode value) through selector 1; `light_read_displaymodes` reads 0x40 entries (0x80 bytes); `initVC1` writes 0x40 zero bytes after setting
the address to 0 (32 entries), and the retrace handler walks 32 swap slots. The chip has 64 entries of 16 bits, the header's 32 "even" and 32 "odd", which the ide test writes and reads back ([widths](#read-back-widths-the-prom-and-ide-power-on-tests)) (established); no software addresses past byte 0x7f. The first 32 start out zero, and the mode value's meaning is **unknown** except where [the mode-word layout](did-xmap.md) records it (bits 3:2 bank, 7:4 offset; bits 9:8 are 11 in every word the X server writes and 00 in the kernel's; bit 0 and bits 14:12 unknown), and one bit: the kernel's retrace handler (`lightRetraceHandler`, `light_retrace.o`) sets or clears bit 1 of the
second byte of the entry that a pending swap-buffer request names, once the request counts down to zero at vertical retrace.
Bit 1 of that byte selects between the two image buffers of a double-buffered window, **inferred** from its use only for
`lightSchedSwapBuf` requests.

- `lightSchedSwapBuf` (`lg1.a(light_retrace.o)` 0x3bc): queues a swap for one display ID. It returns 22 for an ID outside 0 to 31,
  and 16 with the message "wid %d already swapping buffers" if that ID's 16-byte slot is busy. Otherwise, at `splretr`
  level, the slot takes the retrace countdown (at least 1), the buffer byte, the requesting node and a busy flag, the pending
  count goes up and it returns 0. **Established** from both early returns and the slot stores between 0x44c and 0x4a0.

## Readback and the retrace handler

Added from the kernel retrace and cursor code and the X server (IRIX 5.3 and 6.5). Tags and addresses are on the [LG1 board page](../../platforms/lg1/README.md#kernel-and-x-server-irix-53-and-65-what-the-model-needs-beyond-the-prom).

- **Every window is read, not only written (established).** `light_read_displaymodes` reads 0x40 two-byte entries from window 1, `light_read_scan` reads the frame and line tables from window 2 after loading their pointers from register 0x40 and 0x41 of window 0, `light_read_auxmapindex` reads register 0x62, and `lightReadDisplay` copies all of them to user space (request 20006). A model must return what was stored.
- **Read cycle (established for the sequences, inferred for the cause).** A single byte is read with `CONFIGSEL`, a GO read of `RWVC1` whose value is ignored, a delay and a read of `RWVC1`. A run of bytes is read with one ignored GO read and then only GO reads, one per byte. Both are consistent with a GO read that returns the byte fetched by the previous GO read and starts the next fetch (advancing the address counter), and a plain read that returns the byte of the last fetch. A model where a GO read returns and advances at once would make every bulk reader lose its first byte.
- **The address counter is readable (established).** The retrace handler and `lightPositionCursor` select `CONFIGSEL` 4, read, and select 5, read, to learn the low and high bytes of the counter, then write the same bytes back (the low byte is stored again unchanged right after the read). `CONFIGSEL` itself is read first and restored last. A flat counter that reads back what the last write or auto-increment left satisfies this.
- **The odd-address workaround (established as a sequence, inferred as a mechanism).** If the saved low byte is odd and the saved selector is 1 or 2, the handler first sets the address to 0x0080 and reads window 0 once, and when it has finished steps the counter back by one and writes that byte through the saved window. The byte it writes was read from register 0x80, so for the restore to be harmless register 0x80 must read as the last byte transferred through any data window (a data latch). The handler reads register 0x80 only after a window transfer has already run, so the latch has normally been loaded; its value before any transfer is **unknown** and does not matter to shipped code, which reaches that path only after early initialisation. Whether register 0x80 exists in the file otherwise is **unknown**; no shipped code writes it, and the data sheet would settle it.
- **The X server initialises the VC1 itself.** After the kernel it rewrites registers 0x40 to 0x45 and 0x60 to 0x63 and loads the SRAM at other addresses; the values are on the board page. The register meanings are unchanged ("unknown"); a model that stores and returns them is enough for software, and the display-id mechanism that turns the tables into a colour-map bank and buffer per pixel remains the open question below.

## What the PROM does with it

Established that the PROM mirrors the kernel: it clears the cursor and mode window, loads the two timing tables from its own
copy (lengths 562 and 42), writes the same register values, and finishes by writing SYS_CTL 0xb9 (video off), then its
unblank routine turns the output on. Read in full: the table loads and register writes at PROM 4.0.5D 0xbfc0fd00 to
0xbfc0fe40 and 0xbfc10040 to 0xbfc100dc; the function mapping to the kernel's `initVC1` is by pattern (the stores match one for
one), so **inferred** for the parts not compared byte by byte.

## Reset state and revisions

- **Reset values.** Unknown: no shipped software reads a VC1 register, the address counter or `SYS_CTL` before it has written it, and no VC1 data sheet is held (searched the Library by part number `L1A6654` and by maker); would be settled by the LSI Logic VC1 data sheet or a read of the registers straight after power-on, which the project does not plan. What software leaves afterwards is in [Internal register file](#internal-register-file-configsel-0) and [SYS_CTL](#sys_ctl-configsel-6): the PROM writes `SYS_CTL` 0x03 (video and cursor off) before anything else, so it does not rely on a reset value.
- **Revision.** Read through `CONFIGSEL` 3 as `(value & 7) - 1`; zero stops the kernel initialising the chip ([Identity](#identity)). The photographed board carries revision B silicon. What differs between revisions of the part, and what a real revision B returns, is unknown; would be settled by the data sheet or a run on a board.

## Bring-up sequence

**Established** from the kernel's `initVC1` and the PROM ([what the PROM does](#what-the-prom-does-with-it), [the kernel's probe and initialisation](../../platforms/lg1/README.md#kernel-probe-and-initialisation)): read the revision, write `SYS_CTL` 3 (video and cursor off), load the video-timing line and frame tables into SRAM ([SRAM layout](#sram-layout), bytes in [timing tables](timing-tables.md)), write the table pointers and the video, display-ID and blanking registers ([register file](#internal-register-file-configsel-0)), clear the cursor glyph and mode window, load the display-ID tables, then write `SYS_CTL` 0xfc (kernel) or 0xb9 (PROM, video off until its unblank runs). The pixel clock is programmed first through the `WCLOCK` port ([clock bytes](timing-tables.md#clock-programming-bytes)). Which order the chip needs, as against what the code does, is unknown; would be settled by the data sheet.

## Interrupts

The VC1 has no interrupt status or acknowledge register that software touches, but `SYS_CTL` bit 0 is its interrupt
enable, active low (header). The kernel leaves it enabled (0xfc), the PROM disabled (0xb9, 0x03). Vertical retrace reaches
the CPU on GIO line 2 (INT2 local 1 bit 7) and is acknowledged at the INT2, not at the board
([kernel interrupts](../../platforms/lg1/README.md#kernel-interrupts)). That the VC1 is the source, one pulse per frame
while bit 0 is clear, is **inferred** from that bit; the board schematic would settle it. The frame rate is set by the
timing tables and pixel clock, which are not decoded: **unknown**, would be settled by the data sheet. The REX1 FIFO
interrupt, on GIO line 0, is the raster engine's.

## Errors, timing and ordering

All **established** for the sequences, **inferred** for causes unless marked.

- Every write is a store to the port and a second store to its GO alias, 0x800 higher; the second moves the byte to the chip ([addressing](#how-the-chip-is-addressed)).
- A read is a selector write, a GO read whose value is dropped, a delay (the revision read waits one microsecond) and the read of the port; a run of bytes needs only the first dropped read ([readback](#readback-and-the-retrace-handler)). The first byte of a run is the previous fetch, so a model that returns the byte at the counter on every read is one byte out.
- The 16-bit address counter is shared by the three data windows, advances after each data byte and is readable. The retrace handler saves and restores it and the selector because it can interrupt a user program mid-access; with an odd saved low byte and window 1 or 2 selected it reads register 0x80 first as a workaround ([errata](#errata-and-driver-workarounds)).
- Bits above a register's width read back 0 after ones are written ([widths](#read-back-widths-the-prom-and-ide-power-on-tests)).
- Unknown, and no shipped software depends on it: what the chip does with `CONFIGSEL` 7. Also unknown: a counter past the SRAM end, or with a write while a table is being scanned; would be settled by the data sheet. No shipped software issues them.

## Errata and driver workarounds

Three workarounds are known.

- The retrace handler's odd-address step under [readback](#readback-and-the-retrace-handler) (a quirk of the address
  counter, **inferred**).
- Revision A PAL timing: the PROM library sets bit 15 of `VID_EP` (**established**, IRIX source).
- Revision value 0: the X server's SRAM loader, for source bytes d0, d1, d2, d3 and so on, first writes d1 twice at the
  load address, sets the address again, then sends d0, d3, d2, d5, d4, and so on: each even byte with the odd byte of the
  next pair (**established**, `lg1mc.so` 0x5f1f8790). That such a part stores an odd byte one word late is **inferred**. The
  extra line-table entry for the same revision ([display IDs](did-xmap.md#line-table-record-spans-of-display-id-along-one-row))
  is probably padding for it (**inferred**). The kernel does not initialise a revision 0 part at all.

No errata list is held. Other silicon faults are **unknown**; the data sheet or an LSI Logic note would settle them.

## Wiring on the Entry board

The VC1 sits on the daughter card of the photographed board with the colour map, its SRAM external, reached only through the REX1 `RWVC1` port and `CONFIGSEL` ([Identity](#identity), [chips on the board](../../platforms/lg1/README.md#chips-on-the-board)). Which video-timing outputs go where (blank and sync to the colour map and the monitor, the pixel clock source) is known only from what the PROM programs: **unknown**, would be settled by the board schematic or the data sheet. Interrupt line: [Interrupts](#interrupts).

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Internal register file](#internal-register-file-configsel-0) |
| reset values | Unknown: the reset value of the VC1 registers, the address counter and `SYS_CTL`, since the PROM writes `SYS_CTL` before anything else; would be settled by the LSI Logic VC1 data sheet or a register read straight after power-on |
| bring-up sequence | [Bring-up sequence](#bring-up-sequence) |
| interrupts | [Interrupts](#interrupts) |
| DMA and descriptor formats | [SRAM layout](#sram-layout) |
| byte order | [How the chip is addressed](#how-the-chip-is-addressed) |
| error behaviour | [Errors, timing and ordering](#errors-timing-and-ordering) |
| timing and ordering | [Errors, timing and ordering](#errors-timing-and-ordering) |
| revision differences | [Reset state and revisions](#reset-state-and-revisions) |
| software expectations (IRIX, PROM, Linux) | [What the PROM does with it](#what-the-prom-does-with-it) |
| pixel formats and arithmetic | [Glyph format](cursor.md#glyph-format) and [mode word layout](did-xmap.md#mode-word-layout) |
| algorithms | [How the timing tables are put together](timing-tables.md#how-the-tables-are-put-together) |
| errata and driver workarounds | [Errata and driver workarounds](#errata-and-driver-workarounds) |
| board wiring | [Wiring on the Entry board](#wiring-on-the-entry-board) |

Checklist: complete

## Open

The video timing byte format and the fields named but never written are open; see [questions/README.md](../../questions/README.md).

## Cold read

Last read at 7b436d683f99 on 2026-12-28, against the QEMU model at `sgi-origami` 0adb7c17ae11.

Model approximations, where the page now says more than the model does:

- The cursor colours are always entries 0x21 to 0x23; the submap field of `CUR_MODE` is ignored, so the PROM's entries 1 and 2
  are not used ([cursor](cursor.md#what-a-model-must-do)).
- The retrace pulse follows `SYS_CTL` bit 2 (video on), not bit 0 (interrupt enable), and runs at a fixed 60 Hz.
- Register 0x80 returns the last byte moved through a data window.
- Mode word bit 0 turns a pixel into a nibble chosen by bit 1, from an inferred fit.
- With the display-ID generator off every pixel uses DID 0's mode word; no shipped software displays in that state.
- Window 3 returns the revision at any address, and window 1 stores 256 bytes of which the even half is shown.

Hardware-only gaps:

- Reset values of the registers, the counter and `SYS_CTL`.
- What a real rev B returns as its revision, and whether register 0x80 exists.
- The video timing byte format, the frame rate, and the `VID_*`, `BLKOUT_*` and other registers no software interprets.
- Mode word bits 0, 9:8 and 14:12, what selects the odd half, and what `CUR_MODE` low bits 0xcb select.
- The SRAM part size and the counter's behaviour past it.
