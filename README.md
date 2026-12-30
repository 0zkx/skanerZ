# Skaner Z

Cheat scanner for Minecraft Java servers. A server admin runs it on a player's PC during a check, with the player's consent, and gets a list of things worth looking at.

**English** | [Polski](README.pl.md)

- One `.exe`, no installation
- Interface in English and Polish
- Every result opens to show what was found and where

> **A result is not a verdict.** Red means a known trace was found, yellow means "check it yourself". A clean scan does not prove that the player is clean either. Talk to the player before you decide.

## What it checks

| Area | What the scanner looks at |
| --- | --- |
| Game | Launch arguments, Java agents, threads, libraries and classes inside the running game, network connections |
| Memory | Signatures of known cheat clients |
| Injection | Unsigned libraries and code that does not belong to any loaded library |
| Mods | Every `.jar` is compared with Modrinth, so a cheat renamed to look like a normal mod stands out |
| Deleted files | Recycle bin, NTFS journal, and deleted mods whose content is still on the disk |
| History | Programs that were started (BAM, UserAssist, Prefetch), PowerShell history, game logs |
| Windows | Services that record traces, Defender, the `hosts` file |
| Kernel | Protection settings and drivers known from cheat loaders |
| USB | Connected and recently removed devices, boards that act as a mouse or keyboard |
| Macros | AutoHotkey, autoclickers, mouse and keyboard software |
| Recording | OBS, Medal, NVIDIA and other recorders, and whether something is being recorded now |

At the end you get a timeline of the last events and a report you can copy or save. There are also three separate windows: **Recover** (find permanently deleted files), **Journal** (what was created, changed and deleted on the disk) and **Processes**.

## How to use it

1. Download `SkanerZ.exe` from [Releases](../../releases).
2. Start Minecraft and join the server.
3. Run the scanner **as administrator**. Without it some checks are skipped, and the results say so.
4. Click **Scan** and open the cards to see the details.

Requirements: 64-bit Windows 10 or 11.

An antivirus may warn about the program, because it reads the memory of another process to check the running game. Nothing is sent anywhere except the Modrinth lookups described below.

## Privacy

- The only service the scanner contacts is [Modrinth](https://modrinth.com). It sends SHA1 hashes of files and mod IDs, never the files themselves.
- A report is saved only when you click **Save to file**. It contains the in-game name and the Windows user name, so do not post it publicly.
- The scan does not delete or change the player's files. Files are written only when you click Restore, Recover or Save.

## License

Skaner Z is **free to use but closed source**. You may download and run it for free; you may not resell it, re-upload it, modify it or try to recover its source code. See [LICENSE](LICENSE) for the full terms (English and Polish).

Bundled parts under their own licenses: fonts (SIL Open Font License 1.1), the Eclipse Temurin JDK (GPLv2 with the Classpath Exception), and the Voidly / Anime / Racing style artwork, which belongs to its owners (the Voidly logo is used with permission).

Not affiliated with Mojang, Microsoft or Modrinth.
