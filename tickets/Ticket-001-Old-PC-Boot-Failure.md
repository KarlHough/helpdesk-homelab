# Ticket 001: Old PC fails to boot Windows (hardware diagnosis and rebuild)

| | |
|---|---|
| **Opened** | 14 Dec 2026 |
| **Closed** | 16 Dec 2026 (monitoring stability) |
| **Machine** | Custom desktop: Gigabyte B365M DS3H, Intel Core i5-9400F, 240GB Toshiba TR200 SATA SSD |
| **Original OS** | Windows 10 (Spanish language) |
| **New OS** | Windows 11 Enterprise Evaluation (free, 90 days) |
| **Result** | Booting and stable, 16GB RAM now detected |

> The old install was in Spanish, so the early screenshots are too. Photos are of the screen, cropped for this page.

## Summary

The PC would not start Windows and kept returning to the recovery menu. Software repairs (Startup Repair, System Restore, `sfc`, `chkdsk`) all failed, so I reinstalled Windows. The reinstall then failed in several different ways (stalling, shutting down, a boot loop, and the SSD disappearing from Setup entirely). That pattern pointed away from Windows and toward hardware. I found a **RAM stick that was not being detected** and **loose SSD cables**, reseated both, reinstalled, and the PC has been stable since, including overnight.

## 1. Symptoms (14 Dec)

The PC booted into the Windows recovery menu. Choosing Windows 10 ended in a blue screen with the stop code `PROCESS1_INITIALIZATION_FAILED`.

![Windows recovery menu in Spanish](../images/001-01-recovery-menu.jpg)

![Blue screen on starting Windows 10](../images/001-02-bsod-stop-screen.jpg)

## 2. Software repair attempts (14 Dec)

**Startup Repair** ran to the end and returned to the recovery menu, so it did not fix the problem.

![Recovery menu again after Startup Repair](../images/001-03-recovery-after-startup-repair.jpg)

**System Restore** had no restore points to use.

![System Restore: no restore points](../images/001-04-system-restore-no-points.jpg)

## 3. Checking the hardware from the recovery command prompt

The drive reported OK (`wmic diskdrive get model,status,size`). This is a basic check only, not a full health test.

![wmic diskdrive output: Toshiba TR200, 240GB, status OK](../images/001-05-drive-check-wmic.jpg)

CPU and memory (`wmic cpu get name`, `wmic memorychip get capacity`). **Only one 8GB memory stick was reported, even though two are fitted.** I did not notice this at the time, and it turned out to matter.

![wmic cpu and memorychip output](../images/001-06-cpu-ram-check.jpg)

`chkdsk C:` found no problems, but C: was only the 50MB System Reserved partition. Windows itself was on D:.

![chkdsk on the System Reserved partition](../images/001-07-chkdsk-system-reserved.jpg)

`dir D:` showed Windows on D: with only about **1GB free** on a 240GB drive.

![dir D: showing about 1GB free](../images/001-08-dir-d-low-space.jpg)

## 4. Freeing space

Since nothing on the PC needed keeping, I deleted two game folders (`SteamLibrary` and `Riot Games`) with `rmdir /s /q`. Free space went from about 1GB to about **47.6GB**. Windows still did not start.

![dir D: after deleting the games: about 47.6GB free](../images/001-09-space-freed.jpg)

## 5. System file repair attempts

An offline `sfc /scannow` failed with "Windows Resource Protection could not perform the operation".

![sfc /scannow failing](../images/001-10-sfc-failed.jpg)

`chkdsk D: /f` did not complete cleanly either.

![chkdsk D: /f](../images/001-11-chkdsk-d-fix.jpg)

`sfc` failed again on the retry.

![sfc retry](../images/001-12-sfc-retry.jpg)

`dism /image:D:\ /get-currentedition` returned error 2, so I could not even read which edition of Windows was installed.

![DISM error 2](../images/001-13-dism-error.jpg)

### Decision: clean install

Nothing on the PC needed keeping and four different repair tools had failed, so I decided on a clean install. I chose the free **Windows 11 Enterprise Evaluation** because it can join a domain and host Remote Desktop, which Windows Home cannot. That suits the later Active Directory and remote support labs.

## 6. Reinstall problems (15 Dec)

I made the installer USB with Rufus (GPT, UEFI) and booted from it.

**Legacy boot refused.** My first boot used the legacy entry, and Rufus's boot message said the media is UEFI-only. Choosing the `UEFI:` entry in the boot menu fixed it.

![Rufus message: BIOS/legacy boot of UEFI-only media](../images/001-14-legacy-boot-error.jpg)

**TPM 2.0 missing.** Setup refused to continue because it could not find a TPM. The CPU has a built-in one (Intel PTT), so I enabled it in the BIOS (Advanced Mode).

![Setup: this PC doesn't meet Windows 11 requirements (TPM 2.0)](../images/001-15-tpm-requirement.jpg)

**First install attempt.** I deleted the old partitions and installed to the SSD.

![Setup partition screen](../images/001-16-partition-screen.jpg)

The install failed at around 10%, leaving a partial set of partitions on the SSD. The PC also shut itself off once while loading the installer.

![Partitions left after the failed install](../images/001-17-partitions-after-failed-install.jpg)

A retry got further, but stalled at **42%**. After the next restart the PC returned to the first Setup screen, then went into a boot loop.

![Installing, stuck at 42%](../images/001-18-install-stalled-42.jpg)

## 7. Finding the hardware causes

**RAM.** Two sticks were physically fitted (DDR4, which this board takes), but earlier only one had been reported, and one looked not fully seated. A half-seated stick can cause random shutdowns, failed installs and corrupted files. I reseated both. (The BIOS memory page showed the speed and voltage but not per-slot detail, so I confirmed the result later in Windows.)

![BIOS Advanced Memory Settings page](../images/001-19-bios-memory-settings.jpg)

**The SSD disappears.** At one point the boot menu showed no Windows Boot Manager entry, meaning the SSD held nothing bootable.

![Boot menu with no Windows entry](../images/001-20-boot-menu-no-windows.jpg)

Then Setup showed **only the USB stick** as a disk. The 240GB SSD had dropped out entirely.

![Setup showing only the USB stick: SSD missing](../images/001-21-setup-ssd-missing.jpg)

A drive that appears and disappears usually means a connection problem. I opened the case and found the SSD's SATA data and power cables in the compartment under the power supply cover, then pushed both connectors in firmly. (I did not open the power supply itself.)

![Inside the case](../images/001-22-inside-case.jpg)

The SSD then reappeared in Setup with a full set of partitions.

![Setup: SSD detected again](../images/001-23-setup-ssd-detected.jpg)

Booting from it, though, gave a new blue screen: **`NTFS_FILE_SYSTEM` (0x24)**, a file system error. A fresh install should not have a damaged file system, so this fits data being corrupted while it was written during the earlier unstable attempts. I wiped the partitions and reinstalled.

![NTFS_FILE_SYSTEM stop code](../images/001-24-ntfs-stop-code.jpg)

## 8. Result (15-16 Dec)

The reinstall completed and Windows reached the setup screens. It installed its updates without a crash, which is a decent stress test of the drive and memory.

![Windows installing updates](../images/001-25-windows-updates.jpg)

Task Manager now shows **16.0GB DDR4, 2 of 4 slots used**, so both memory sticks are detected. Disk activity was at 100% straight after the install and settled once the updates finished.

![Task Manager: 16GB DDR4, 2 of 4 slots](../images/001-26-task-manager-16gb.jpg)

I left the PC running overnight (about 18 hours, with sleep disabled): no crash, restart or stop code.

## Root cause

**Most likely hardware:** one RAM stick not properly detected and loose SSD cables. Together these explain the original boot failure, the `chkdsk` that never finished, the install failing at 10% and stalling at 42%, the boot loop and the `NTFS_FILE_SYSTEM` error. A nearly full drive (about 1GB free) may have made things worse.

**What I did not prove:** which of the two (RAM or the SSD connection) was the main culprit, because I fixed both at the same time. I also did not run a memory test or a SMART health check on the SSD.

## What I learned

- Repair tools cannot fix hardware faults, and when several different fixes fail, that failure is itself a clue.
- A command output that doesn't match what is physically installed (one memory stick reported, two fitted) is worth chasing straight away.
- Different, apparently random failures across attempts (stalls, shutdowns, a disappearing drive) point toward hardware.
- A stop code or error code makes diagnosis much faster. Without one, retry once and record exactly where it fails.
- Windows 11 setup needs TPM 2.0, and Intel PTT is often just switched off in the BIOS.
- Keep a photo trail from the start. It made this write-up possible.

## What I would do differently

Check the seating of the RAM and cables, and the BIOS memory and drive lists, before running repair tools. Run MemTest86 and a SMART check straight away if a PC fails in several different ways.

## Follow-up

The PC is now `LAB-CLIENT01` and is used for [Ticket 002: remote support practice](Ticket-002-Remote-Support-Practice.md). If crashes return, the next steps would be to test each RAM stick on its own with MemTest86, check the SSD health (SMART) and replace the SATA cable.
