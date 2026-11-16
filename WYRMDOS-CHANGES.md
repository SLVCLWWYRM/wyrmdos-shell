# WYRMDOS — changes from FreeDOS

WYRMDOS is SilverClaw Gaming's fork of the **FreeDOS kernel** and the **FreeCOM
shell**, tuned for the WYRM486M. The FreeDOS copyright and the GPLv2 license are
kept in full — WYRMDOS stays open source. These are the only files we changed:

## Kernel  (fork: SLVCLWWYRM/wyrmdos-kernel, from FDOS/kernel)

- **kernel/main.c** — startup banner now reads
  *"WYRMDOS — the WYRM PC's DOS, based on the FreeDOS kernel"* with
  *"WYRMDOS changes (C) 2026 SilverClaw Gaming — GPL"*. The original FreeDOS
  copyright line is kept underneath it.
- **kernel/config.c** — the kernel looks for **WYRMCFG.SYS** first, then falls
  back to CONFIG.SYS, so a WYRM PC can ship its own config without stepping on a
  user's CONFIG.SYS.
- **sys/fdkrncfg.c**, **sys/sys.c** — the kernel binary is named **WYRMIO.SYS**
  (FreeDOS ships it as KERNEL.SYS).
- **boot/boot.asm**, **boot/boot32.asm**, **boot/boot32lb.asm** — the boot
  sector loads **WYRMIO.SYS** instead of KERNEL.SYS.

## Shell  (fork: SLVCLWWYRM/wyrmdos-shell, from FDOS/FreeCOM)

- **shell/ver.c** — the shell identifies itself as **"WYRM.COM (FreeCOM)"**.
- **shell/init.c** — AUTOEXEC.BAT handling (WYRMDOS note).
- **config.h** — WYRMDOS build settings.

Everything else is FreeDOS, unchanged, under the GNU GPL v2. Huge thanks to the
FreeDOS project — WYRMDOS stands on their work, and says so.

— one hacker with a dream, + BYTE
