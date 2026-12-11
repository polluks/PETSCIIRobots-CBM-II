Objective
- Port the PETSCII Robots source in /root/ai/PETSCIIRobots-CBM-II (currently a PET 4032/ACME build) to run on the Commodore CBM-II (6509) platform.

Requirements
- User instruction is only: "port to CBM-II" — no further stated constraints, target model, or scope.
- Source is ACME syntax (!to, !byte, !source, !PET, !SCR); build output should remain an ACME-assembled CBM-II program.

Decisions
- Target 40-column CBM-II models (710/720) to preserve the game's existing 40x25 PETSCII layout.
- Keep game logic running in bank 1 (full 64K RAM); use bank 15 indirect access ($01 = 15) for video RAM, I/O, and KERNAL/ROM resources.
- Use a shadow screen at bank-1 $8000-$83E7 and copy it to bank-15 video RAM $D000-$D7FF.
- Replace PET VIA/IRQ/input/sound/load hardware paths with CBM-II equivalents; final trampoline placement still being validated.
Work State

Completed
- Reconnaissance: repo is a PET 4032 port with 6502/ACME source, no existing CBM-II work; acme, xcbm2, xcbm5x0, x64, c1541, da65 available.
- Assembled original source successfully: acme PETROBOTS12.ASM produced petrobots, 17,878 bytes starting at $0401 (ends near $49D5).
- Confirmed CBM-II memory map from VICE cbm2mem.c:
- Banks 0-14 are full RAM (depending on installed ramsize); bank 1 always full 64K.
- Bank 15: $0000-$07FF RAM, $0800-$BFFF ROM, $C000-$CFFF unused, $D000-$DFFF I/O, $E000-$FFFF ROM.
- $00 = execution bank register, $01 = indirect bank register; reads of $00/$01 return bank numbers.
- Zero page and stack are per-execution-bank (mem_page_one is exec bank's page 1).
- Indirect addressing uses $01 for data access; pointer fetch behavior validates against working clock example, where pointers are written while exec=1.
- VICE binary-monitor client /tmp/opencode/vmon.py works after removing -limitcycles; confirmed bank list, registers, per-bank memory writes.
- Confirmed bank 1/15/2 are independent at $0400; bank-15 $D000 video RAM and $D800 CRTC are writable (CRTC via bank 16 io).
- Identified CBM-II KERNAL/BASIC vectors:
- $FF9F SCNKEY, $FFD2 CHROUT, $FFD5 LOAD, $FFE4 GETIN.
- IRQ vector at $FFFE -> $FBD6; handler dispatches via $0300 (IRQ) / $0302 (BRK).
- $FFE1 = jmp ($0314).
- Keyboard buffer uses $C5/$C6, not PET $009E.
- Examined CBM-II clock example (/tmp/opencode/clock_init.asm, /tmp/opencode/clock_clock.asm):
- BANK15/BANK1 set only $01.
- KERNAL far calls set both $00 and $01 to 15, with code duplicated in bank-15 low RAM so execution can continue while exec=15.
- Stack per bank remains balanced because the caller's return address stays on bank-1 stack.
- Determined level/tileset files are PRG images: tileset.pet = $5000 + 2816 bytes; level-* = $5D00 + 8960 bytes.
- Enumerated hardware-dependent code and game layout/entry points; no repo modifications made; working tree clean at commit 83058d1.

Active
- Choosing final architecture:
- Relocate game origin from $0401 to $0800 so $0400-$07FF is free in both banks for a far-call trampoline, or keep $0401 and place trampoline in bank-1 free $0200-$03FF (bank-15 $0334-$03FF is used by KERNAL).
- Run game in bank 1 with $01=15 for screen/keyboard/SID/CIA access; own IRQ handler at bank-1 $FFFE using a CIA1 timer for ~60 Hz.
- Determine BASIC LOAD/SYS bank behavior (whether PRG loads to bank 1 and whether SYS sets execution bank).
- Researching/validating KERNAL far-call trampoline and keyboard scanning under VICE.

Blocked
- Need to confirm how CBM-II BASIC LOAD/SYS selects the bank, and whether a PRG loaded at $0401/$0800 runs with exec bank 1.
- Need to confirm CBM-II KERNAL keyboard buffer/scan behavior if using SCNKEY/GETIN, versus implementing direct TPI ($DF00) scanning.
- Need to settle 40-column CRTC/chargen setup and chargen compatibility with PETSCII graphics.

Next Move
1. Create a tiny PRG (BASIC stub + marker writes) in a D64 or via binary monitor; test LOAD/RUN/SYS to see which bank receives it and current $00/$01.
2. Test a bank-1 far-call trampoline copied to bank-15 $0400-$07FF (or equivalent) calling $FFE4/$FF9F; verify stack return and keyboard behavior.
3. Determine CBM-II timer/IRQ source (~60 Hz) and IRQ vector setup; prototype handler at bank-1 $FFFE.
4. Implement port changes: CBM-II startup, 40x25 CRTC/chargen, shadow-screen blit, keyboard/IRQ, SID sound replacement, and disk/load handling.
5. Reassemble with ACME and smoke-test under xcbm2 -model 710/720 with binary-monitor memory checks/screenshots.

Relevant Files
- /root/ai/PETSCIIRobots-CBM-II/PETROBOTS12.ASM: main game source; hardware startup/IRQ/screen/sound/input/disk code.
- /root/ai/PETSCIIRobots-CBM-II/BACKGROUND_TASKS.ASM: unit AI/background routines, !SOURCEd at line 4823 of main file.
- /root/ai/PETSCIIRobots-CBM-II/tileset.pet: PRG tile data, load address $5000, 2818 bytes.
- /root/ai/PETSCIIRobots-CBM-II/level-a … level-n: PRG map files, load address $5D00, 8962 bytes each.
- /tmp/opencode/vmon.py: working VICE binary-monitor Python client.
- /tmp/opencode/cbm2mem.c: VICE CBM-II memory map and bank-register implementation.
- /tmp/opencode/kernal.asm: disassembled CBM-II KERNAL; vectors, IRQ, LOAD/keyboard handlers.
- /tmp/opencode/basic.asm: disassembled CBM-II BASIC 4.0; LOAD/SYS and bank handling.
- /tmp/opencode/clock_init.asm, /tmp/opencode/clock_clock.asm: CBM-II banking/KERNAL-call/IRQ example.
- /usr/share/vice/CBM-II/: CBM-II KERNAL/BASIC/chargen ROMs and keymaps.

Important Context
- Original PET hardware references requiring replacement: screen RAM $8000-$83E7; VIA $E841/$E843/$E848/$E84A/$E84B/$E84C; KERNAL $FFD2 CHROUT, $FFE4 GETIN, $F356 load, IRQ $E455; keyboard buffer $009E; IRQ vector $0090/$0091; ROM check $C353.
- $FFE4 GETIN call sites: lines 145, 148, 158, 473, 711, 843, 1657, 1777, 3019, 3033, 3155, 3708, 3872, 4133.
- $FFD2 CHROUT call sites: lines 266, 276.
- Disk load call sites: $F356 at lines 2345 and 2375.
- SNES controller I/O $E841 at lines 389-406.
- Game data layout: DESTRUCT_PATH=$5000, TILE_ATTRIB=$5100, tile arrays $5200-$5A00, unit arrays $5B00-$5EFF, map $6000 (8K), screen $8000-$83E7.
- Zero-page game variables use $23-$3B; screen pointer $FB-$FC.
- Original build starts at $0401 with BASIC SYS 1037 stub.
- CBM-II 6509 runs 6502-compatible if $00/$01 untouched; reset leaves both at 15.
- CBM-II I/O: SID $DA00, CIA $DC00, UART $DD00, IEEE-488 TPI $DE00, keyboard TPI $DF00, CRTC $D800.
- Clock example's IRQ reads $DE07; $DE06 bit 4 appears related to chargen/graphics selection.
- Working tree still has no modifications; initial commit 83058d1.
