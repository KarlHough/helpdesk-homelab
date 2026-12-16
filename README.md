# Helpdesk homelab: rebuilding a broken PC and practising remote support

A hands-on project from December 2026. I took a broken desktop that wouldn't start Windows, diagnosed it, rebuilt it, and am now using it as a "user's computer" to practise the kind of problems a first-line IT support role deals with. Each piece is written up as a ticket, with screenshots and what I learned, including the things that went wrong.

## The tickets

| Ticket | What it covers | Status |
|---|---|---|
| [001: Old PC fails to boot Windows](tickets/Ticket-001-Old-PC-Boot-Failure.md) | Boot failure, failed repairs, hardware diagnosis (RAM and SSD cables), clean install of Windows 11 | Resolved |
| [002: Remote support practice](tickets/Ticket-002-Remote-Support-Practice.md) | Remote Desktop, a standard and an admin user, password reset, a stopped Print Spooler | Ongoing |

## What this shows

- **Systematic troubleshooting.** Moving from software repairs (Startup Repair, System Restore, `sfc`, `chkdsk`, DISM) to hardware causes when the repairs failed, and recording what each step showed.
- **Hardware diagnosis.** Spotting that only one of two RAM sticks was being reported, and tracing a disappearing SSD to loose cables.
- **Windows installation.** Building a bootable USB with Rufus, UEFI versus legacy boot, enabling TPM 2.0 (Intel PTT) in the BIOS, and partitioning.
- **Remote support.** Setting up and using Remote Desktop, and understanding why a standard user needs to be in the Remote Desktop Users group.
- **User and service administration.** Creating accounts, standard user versus administrator (UAC), resetting a password, and diagnosing a stopped service from its error code (0x800706ba).
- **Documentation.** Symptom, checks, cause, fix, how it was confirmed, and what I would do differently.

## Lab environment

| | |
|---|---|
| Client PC | Gigabyte B365M DS3H, Intel Core i5-9400F, 16GB DDR4, 240GB SATA SSD |
| Operating system | Windows 11 Enterprise Evaluation (free for 90 days, can join a domain and host Remote Desktop) |
| Support PC | My main Windows PC |
| Tools used | Windows Recovery Environment command prompt, `wmic`, `chkdsk`, `sfc`, `dism`, Rufus, Task Manager, `net user`, `sc`, Remote Desktop Connection |

## Notes

- The original Windows install was in Spanish, so the early screenshots are too.
- Lab passwords are throwaway and redacted in the screenshots. Photos are cropped to the screen.
- Ticket 001 states what was and wasn't proven: the likely cause is hardware, but I fixed the RAM and the SSD connection at the same time, so I did not isolate which one was the main culprit.
