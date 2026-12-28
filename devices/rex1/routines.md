# REX1: what the IRIX routines named on these pages do

Also looked up as: LG1 Entry GL routine list, REX1 (Entry) driver and library routines, `libGLcore.so` and `libgl.so` for IP20LG1MC.

One entry per routine that the REX1 pages lean on, so a reader can tell which of them touch the chip and how. The binaries are the
`lg1.a` boot object, the IRIX 6.2 `libGLcore.so`, `libgl.so` and `lg1mc.so`, and the `bongo` demo ([checksums](../../references/irix-files.md)).
**Established** means the whole body was read; **inferred** means the role comes from the stores, constants and calls of a routine that was not
walked path by path. "Context" is the library's per-window software state, and register offsets are those of [registers.md](registers.md).

## Kernel text port (`lg1.a`, `light_tp.o`)

- `light_color` (at 0x10c):
  waits for `CONFIGMODE` bit 0 to clear, keeps the colour index in a module variable and writes it to 0x38 (`COLORREDI`). **Established**.
- `light_pnt2i` (at 0x180):
  after the busy wait writes x to 0xc and 767 minus y to 0x1c, stores 0x30000001 at SET and starts the pixel by reading 0x800. **Established**.
- `light_drawbitmap` (at 0x1c0):
  the console glyph drawer. It adds the saved pen position, issues a no-op GO at 0x800, then 0x300005b9 (17 rows or fewer through a jump table, else a
  16-row unrolled loop) or the 0x300005a1/0x300005a9 pieces, one `ZPATTERN` store at 0x860 per row, and advances the pen. **Established**.

## OpenGL context and state (`libGLcore.so`)

- `__glRexCreateContext` (at 0x0da3ef54):
  allocates 31888 bytes of context, copies the visual description and the per-API dispatch tables into it, fills the implementation limits (2048,
  6144, stack depths), runs the generic early initialiser and, given a share list, joins its display lists. No chip store. **Established**.
- `__glRexInitRGB8` (at 0x0da4b160):
  the 8-bit visual's colour set-up. Initialises the generic buffer record, stores channel maxima 226, 226 and 255 (and the same as floats) and
  installs two routines in the buffer record at offsets 0x40 and 0xa0. **Established**.
- `__glRexInitRGB4` (at 0x0da4a06c):
  the 4-bit counterpart with maxima 255 on every channel and 15 at offset 0x98, the same two hook slots filled with different routines.
  **Established**.
- `__glSetDrawBuffer` (at 0x0da47edc):
  recomputes `AUX1` for a double-buffered window by clearing bits 3:2 of the context's copy, setting 0x4 or 0x8 from the target buffer and the swap
  flag, and storing to chip offset 0x4 only when the value changed. **Established**.
- `__glRexAllocAccum` (at 0x0da3df2c):
  passes its second argument and the two words at offset 0xd54 and 0xd58 to the function pointer held at 0x7abc; it stores nothing on the chip.
  **Established**.
- `__glRexScissorLine` (at 0x0da3fda8):
  compares both end points that the line set-up left at 0x74b0 to 0x7b84 with the scissor box at 0x7408 to 0x7414; a line wholly inside returns 0, any
  other goes to a local clipping routine (near 0x0da3fa9c). No register is written. **Established**.
- `__glim_Clear` (at 0x0da7fa90):
  `glClear`. It raises errors 1282 or 1281, acts only in render mode, calls the buffer record's clear hook (offset 0xd8) for the front, back or both
  colour buffers according to the draw-buffer field, then the depth, accumulation and stencil hooks for their mask bits. **Established**.
- `__glim_Enable` (at 0x0da798cc):
  `glEnable`. A jump table picks the capability, sets its bit in the enable word at context offset 0x6a0 (bit 3 is dither) and marks state dirty;
  capability 3057 also goes through the blend-equation entry. It stores no chip register. **Inferred**.
- `glEnable` (at 0x0db02d54):
  a three-instruction stub: loads the word at offset 0x117c of the dispatch table at address 0 and jumps to it, leaving the arguments alone. **Established**.
- `glClear` (at 0x0db02cc4):
  forwards to whatever the current table holds at offset 0x114c, so the immediate, compile and protocol forms share one export. **Established**.
- `glDrawBuffer` (at 0x0db02cb8):
  forwards the buffer argument untouched by loading the word at offset 0x1148 of that table into t9 and jumping there. **Established**.
- `glColorMask` (at 0x0db02d18):
  no body of its own beyond fetching offset 0x1168 of the table into t9 and branching there; no chip pointer is touched. **Established**.
- `glIndexMask` (at 0x0db02d30):
  tail call through offset 0x1170, so the mask reaches the context only in the routine behind it. **Established**.
- `glLineStipple` (at 0x0db02b14):
  indirect jump by way of offset 0x10bc; the repeat clamp happens in the target, not in these three words. **Established**.

## OpenGL spans, triangles and pixels (`libGLcore.so`)

- `__glRexPickSpanProcs` (at 0x0da40094):
  builds the software span pipeline (clip, stipple, stencil, depth, texture, fog, alpha, blend) and ends it with a chip stage: flat or shaded
  `__glRex...Span` routines when flags 0x1308 allow, otherwise the per-pixel store routines, chosen by colour mode and dither (flag 0x40).
  **Established**.
- `__glRexPickTriangleProcs` (at 0x0da4081c):
  after the generic pick it installs the chip's smooth-triangle filler (slot at offset 0x2f38) only in render mode with no alpha, texture or other
  blocking state, and builds the row command at context offset 0x7b3c (0x32004121, plus 0x20000 shaded, 0x8000 dithered, 0x490 and 0x100000 with a
  depth mask). **Established**.
- `__glRexFlatRGBSpan` (at 0x0da4b59c):
  one run. With enable bit 3 set it writes the three colour registers as value plus 6144.0 and command 0x3000c121, without it adds the red and green
  rounding offsets and uses 0x30004121; `XSTARTI`, `XENDI` (left plus length minus 1), `YSTARTI`, then GO at 0x800. **Established**.
- `__glRexFlatRGBStippledSpan` (at 0x0da4b664):
  the same colour and coordinate stores, a no-op GO, command 0x300045b1 or 0x3000c5b1, then one `ZPATTERN` GO word per 32 pixels from the stipple
  array at context offset 0x770c. **Established**.
- `__glRexShadeRGBSpan` (at 0x0da4b74c):
  adds the three slopes, each biased by plus or minus 6144.0 according to its sign, at 0x50 to 0x58, and runs 0x30024121 (0x3002c121 dithered) as a
  single GO. **Established**.
- `__glRexShadeRGBStippledSpan` (at 0x0da4b8a8):
  the shaded run with a mask, command 0x301245b1 or 0x3012c5b1, fed by `ZPATTERN` GO words at 0x860 from the array at 0x770c. **Established**.
- `__glRexStoreRGBRoundedSpan` (at 0x0da4bcd0):
  writes software-generated pixels one at a time with point word 0x30004001: `XSTARTI`, red and green plus their offsets, then blue at 0x84c, which
  draws. It calls `__glSetDrawBuffer` around the run when both buffers are selected. **Established**.
- `__glRexStoreRGBDitheredSpan` (at 0x0da4bdd4):
  the dithered twin, word 0x3000c001 and colours biased by 6144.0 alone, reading four floats per pixel from the buffer at 0x7704. **Established**.
- `__glRexDownloadCurrentColor` (at 0x0da3caa0):
  writes the context's current colour (offsets 0xa8 to 0xb0) to 0x3c, 0x44 and 0x4c as value plus 6144.0, adding the two rounding offsets to red and
  green when enable bit 3 is clear. **Established**.
- `__glrexim_FastColor3ubv` (at 0x0da3dd74):
  converts three bytes through the float table at context offset 0xdc8, records the current colour and, unless a flag byte at 0x7c30 is set, loads the
  same three registers as the routine above. **Established**.
- `__glRexRenderBitmap` (at 0x0da3bf20):
  the bitmap draw. Clips the width at column 8188, writes the box to `XSTARTI`, `YSTARTI`, `XENDI`, `YENDI`, and sends one byte per `ZPATTERN` GO in
  the top eight bits, unrolled by eight, with the value at offset 0x7b8c ORed with 0x8 (block) in the command. The static pixel-read routines that
  follow it are separate code. **Established**.
- `__glRexSetInitialParameters` (at 0x0db0487c):
  evaluates a triangle's first colour and depth at the starting edge, per colour mode, stores the per-row and per-pixel steps at offsets 0x75b4 to
  0x7640 of the context and applies the rounding offsets when dither is off; no register is written. **Established**.
- `__glRexComputeSlopes` (at 0x0db046dc):
  solves the plane equations from three vertices, writes the colour gradients to 0x50 to 0x58 biased by plus or minus 6144.0, and keeps depth
  gradients in the context (0x7674 to 0x7684). **Established**.
- `__glRexFillRGBGZSubTriangle` (at 0x0db03b48):
  walks rows of a shaded depth-tested sub-triangle: `XSTARTI`, `XENDI`, `YSTARTI`, start colour, no-op GO, command, then the depth routine at context
  offset 0x7b54 emits the mask; edges and colours advance on the host. **Established**.
- `__glRexFillCIGZSubTriangle` (at 0x0db03e5c):
  the colour-index version of the same loop, carrying a single index value to 0x3c, the red register. **Established**.
- `__glRenderAntiAliasLine` (at 0x0da9ab1c):
  the library's software antialiasing of a line: initialises its line data (call at 0x0da9ab64), builds coverage fragments for the span pipeline and never loads the chip pointer or
  issues the chip's antialias opcodes. **Inferred**.
- `__glGenericPickSpanProcs` (at 0x0daa6cf0):
  assembles the software pipeline including `__glDitherRGBASpan`, the blend variants and the mask spans; it holds no chip stage. **Inferred**.
- `__glPixPickSpanProcs` (at 0x0daef9f0):
  the same pipeline builder for pixel rectangles, ending in the plain or replicating span process stored at offset 0x2fd0; no chip stage.
  **Inferred**.
- `__glDitherRGBASpan` (at 0x0dab52dc):
  software 4 by 4 ordered dither: scales each channel by 16, adds the context float at 0xcd0 and the `__glDitherTable` entry at `(x & 3) + 4 * (y &
  3)`, shifts right 4 and caps at the channel maximum. No chip access. **Established**.

## OpenGL lines (`libGLcore.so`)

The behaviour these produce is on [true lines](true-lines.md).

- `__glRexPickLineProcs` (at 0x0da40a48):
  chooses the chip line routine (thin at width 1, wide above) and the software fallbacks, builds the command base at context offset 0x7b58, and for
  stipple loads `LSPATTERN` (bit-reversed through `__glMsbToLsbTable`) and `LSMODE` = 0xf0000 with the repeat in both low bytes. **Established**.
- `__glRexInitLineData` (at 0x0db04f70):
  per connected run, converts the two vertices to chip coordinates, chooses x- or y-major by octant, and stores start, end and slope fields into the
  context (0x74a8 to 0x7b84) and the chip's integer end registers for the software paths. **Established**.
- `__glRexLine_asm` (at 0x0db05524):
  draws one segment: fractional end points from the float bits, the diamond-exit adjustment by 1024, `XSTARTF`/`XENDF` or the y pair, then calls the
  colour routine at context offset 0x7b68, which writes `MINORSLOPE` and the GO. **Established**.
- `__glRexWideLine_asm` (at 0x0db058f0):
  the same set-up, then one GO store per unit of width to 0x820 or 0x810 with the minor start stepped by 1.0, preceded by the stipple save word 0x2002
  or a reload of `LSPATTERN` and `LSMODE`. **Established**.
- `__glRexSmoothRGBLine_asm` (at 0x0db05da8):
  works out colour change per pixel from the two vertices, writes start colours to 0x3c and 0x44 and slopes to 0x50 and 0x54, blue and its slope with
  the final store at 0x858. **Established**.
- `__glRexSmoothRGBLineD_asm` (at 0x0db060cc):
  the dithered smooth line, identical arithmetic except that the rounding offsets at context offsets 0x7b20 and 0x7b24 are added to the start colour.
  **Established**.
- `__glRexFlatRGBLine_asm` (at 0x0db05eb0):
  adds 6144.0 to the provoking vertex colour, writes red and green, the command, then blue at 0x84c to draw. **Established**.
- `__glRexFlatRGBLineD_asm` (at 0x0db0618c):
  the flat line with the context's red and green offsets (0x7b20 and 0x7b24) folded into the bias. **Established**.
- `__glRexFlatCILine_asm` (at 0x0db05ee4):
  colour-index line: writes the command, then the index plus 6144.0 to 0x83c, which starts it. **Established**.

## IRIS GL clear, pattern and box (`libgl.so`)

- `__GLclear` (at 0x0f096d40):
  the clear dispatcher of `usr/gfx/arch/IP20LG1MC/libgl.so`. It tests the two mode words at offsets 0x5740 and 0x573c below the global pointer and tail-jumps to the immediate, compile
  or protocol form. **Established**.
- `clear` (at 0x0f096d40):
  the exported alias in `usr/gfx/arch/IP20LG1MC/libgl.so` of the dispatcher above, the same 64 bytes: its three targets sit in the table slots at offsets 0x770c, 0x7708 and 0x7168. **Established**.
- `gl_i_clear` (at 0x0f0a5080):
  loads the current window state and calls `_clear`; nothing else happens there. **Established**.
- `gl_c_clear` (at 0x0f0a50bc):
  the display-list compile form. On first use it registers its replay routine, keeping a flag in data at offset 0xba80, then compiles 2 words.
  **Established**.
- `gl_d_clear` (at 0x0f0c1ec4):
  writes token 20 into the server command buffer and flushes the buffer when it is full. **Established**.
- `_clear` (at 0x0f0a7cb0):
  builds the window's two corners as floats plus 6144.0 from the geometry record at state offset 0x178, clears bit 0x40 of the flag word at 0x180,
  calls `__sboxf` unless word 0x7bc is set, and restores the flags. **Established**.
- `__sboxf` (at 0x0f122130):
  filled box: colour to 0x3c to 0x4c, then either stores the command ORed with 0x200 at GO, or for a pattern writes it ORed with 0x480 and one rotated
  `ZPATTERN` GO word per row from the 32-entry table. **Established**.
- `__sboxo` (at 0x0f122340):
  outline box as four lines, with the stipple save word 0x2002 and `LSPATTERN`/`LSMODE` reloads between and after the edges, and wide-line copies
  counted from state offset 0x17c. **Established**.
- `gl_g_defpattern` (at 0x0f109c0c):
  builds a 140-byte pattern record for size 16 or 32 (64 is an error), duplicating halfwords into 32-bit rows, and nulls the table pointer when every
  row is 0xffff. **Established**.
- `gl_setpattern` (at 0x0f109aa0):
  looks the index up, copies the record's table pointer to state offset 0x370 and records a feedback token in feedback mode. **Established**.
- `gl_i_setpattern` (at 0x0f109ecc):
  sign-extends the 16-bit index and calls `gl_setpattern` on the current state. **Established**.
- `_ITRUNC` (at 0x0f0a28cc):
  returns bits 22:11 of its float argument, the integer pixel of a coordinate biased by 6144.0. **Established**.
- `__subtri` (at 0x0f09bea4):
  flat sub-triangle rows: `YSTARTI`, `XENDF`, then `XSTARTI` GO at 0x80c, or with a pattern the rotated row word at `ZPATTERN` GO; spins a delay count
  between rows. **Established**.
- `__subtri_sh` (at 0x0f0e1e3c):
  shaded rows: red per row, then `XENDF` GO at 0x818, or the patterned `ZPATTERN` GO form, stepping colour on the host. **Established**.

## IRIS GL lines, dither and set-up (`libgl.so`)

- `_line2d` (at 0x0f097e38):
  2D fast path. If both ends fall inside the bounds at state offsets 0x1f8 to 0x20c it writes `XSTARTF`, `YSTARTF`, an end register and `MINORSLOPE`
  GO; width above 1 goes to `__xwide` or `__ywide`, and a line outside goes to the general vertex routine. **Established**.
- `__xwide` (at 0x0f0995f8):
  x-major wide line: one GO at `YSTARTF` (0x820) per width step, between the stipple save word 0x2002 and the reload of pattern and mode.
  **Established**.
- `__ywide` (at 0x0f099670):
  the y-major copy loop, stepping `XSTARTF` GO (0x810) downward instead. **Established**.
- `_C_line_alpha` (at 0x0f097fd0):
  alpha-blended line in software: reads the destination pixels under each run back through 0x870 into a stack buffer, blends each one through the two
  function pointers at state offsets 0xacc and 0xabc and writes it back, restoring the stipple registers at the end. **Established**.
- `_C_line_zb` (at 0x0f098c18):
  depth-buffered line: fractional set-up as for `_line2d`, then runs of pixels handed to the depth helper, whose mask drives `ZPATTERN`; it also
  writes the save word 0x2002 at 0x800. **Inferred**.
- `_C_line_sm` (at 0x0f125724):
  the subpixel-smooth form: stores 15 at 0x70, rounds the end points up and down along the major axis, loads colour and slopes biased by 4096.0 and
  draws with words built from 0x1140 or 0x1200. **Inferred**.
- `_C_line_sm_zb` (at 0x0f125e68):
  the same smooth set-up with a depth test per run, command bits 0x3080 and 0x400 for the mask rows. **Inferred**.
- `gl_i_lsrepeat` (at 0x0f0acfd0):
  clamps the repeat to 1 to 255, saves it in the window state and writes `LSMODE` (0x68) as `0xf0000 | n << 8 | n`. **Established**.
- `gl_c_lsrepeat` (at 0x0f0ad070):
  compile form of the repeat call: registers once, then compiles 4 words; no chip store. **Established**.
- `_popattributes` (at 0x0f0a78bc):
  pops the 152-byte attribute record, reports error 48 on underflow, copies the two unpushed frame-buffer fields forward with a copy helper and calls
  a local routine that reapplies the record. **Established**.
- `_dither` (at 0x0f10435c):
  sets or clears bit 0x200 of state word 0x180 and adds or removes command bit 0x8000 in every base command word. **Established**.
- `gl_i_dither` (at 0x0f1043e8):
  immediate entry that calls `_dither` for the current window. **Established**.
- `gl_c_dither` (at 0x0f104428):
  compiles the dither call into the open object as 4 words after registering its opcode once (flag at data offset 0xe76c). **Established**.
- `gl_d_dither` (at 0x0f0d2c0c):
  queues token 506 and the argument (8 bytes) for the server, flushing a full buffer. **Established**.
- `gl_rex_init` (at 0x0f0e34c4):
  first chip set-up for a window: `AUX1` = 2, `RWMASK` = 255, `AWEIGHT` = 0xdb987642, a FIFO level of 9 or 2 (by bit 0x40 of the graphics revision
  word) stored at offset 0x4, then optional environment-variable overrides of the FIFO level and delay count. **Established**.
- `gl_init_wstate` (at 0x0f0e36dc):
  fills a new window state: the six base command words (0x30040001 to 0x30240089) at offsets 0x194 to 0x1ac, identity geometry, default procedure
  pointers, the initialisers for texturing, lighting, curves and NURBS, then the chip set-up above, at offset 0x1e0 of the state. **Established**.
- `shift` (at 0x0f10b9dc):
  shifts an array of 32-bit words left or right by a bit count, unrolled by four; a plain memory helper that touches no register. **Established**.

## IRIS GL pixel read (`libgl.so`)

- `gl_read_span` (at 0x0f110f60):
  after a pipeline sync, stores 0x63 at 0x800 and 0xe3 at 0x0, then reads 0x870 once per four pixels into a word buffer, in blocks of 32.
  **Established**.
- `_fb_to_mem8` (at 0x0f10be7c):
  rectangle read to memory: selects the read source, then per row the start and end coordinates biased by 2048, command 0x6b at GO then 0xeb,
  byte-unpacks 0x870 words for any alignment, and restores `AUX1` from a saved word. **Inferred**.
- `Read_PixInfo` (at 0x0f117bd0):
  the general pixel read (`rectread` family): queries the window and drawmode, issues 0x63 then 0xe3 per row, unpacks to 8, 16, 24 or 32-bit
  destinations, and sets `AUX1` (offset 0x4) through a helper. **Inferred**.

## X server and demo

- `rexValidateWindowGC` (at 0x5f1270f8, `lg1mc.so`):
  GC validation: walks the changed-field mask, installs the drawing procedure tables for fill style, line width and dash style (the stipple fast path
  among them) and stores no chip register. **Inferred**.
- `rrmDoubleBufferWindow` (at 0x5f197284 in `lg1mc.so`, 0x5e8e5f54 in `ng1.so`, 864 bytes each):
  marks a window double buffered, obtains it its own display ID through `FindFreeID` or `StealID` and flags the ID; it works on server records and
  writes no REX register. **Inferred**.
- `init_objects` (at 0x10002040, `bongo`):
  builds the demo's models and colours, then defines sixteen sparse 16 by 16 patterns in a loop from two small tables. **Established**.
