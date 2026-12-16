# Ticket 002: Remote support practice (Remote Desktop)

| | |
|---|---|
| **Opened** | 16 Dec 2026 |
| **Status** | In progress (2 of 6 faults done) |
| **Client PC** | `LAB-CLIENT01`: Windows 11 Enterprise Evaluation, i5-9400F, 16GB RAM (rebuilt in [Ticket 001](Ticket-001-Old-PC-Boot-Failure.md)) |
| **Support PC** | My main PC, using Remote Desktop Connection |
| **Accounts** | `labadmin` (administrator, "the technician") and `testuser1` (standard user, "the caller") |

## Goal

Practise the everyday remote support loop: take a reported symptom, reproduce it as the user, diagnose it as the technician, fix it, confirm the fix, and write it up. I break something on purpose, then work through it as if a user had phoned the helpdesk.

## Setup

1. Found the client's address: the device name and IPv4 address, using `ipconfig`.

   ![Device name before renaming](../images/002-00-device-name.jpg)

   ![ipconfig output](../images/002-00-ipconfig.jpg)

2. Turned on Remote Desktop on the client (Settings, System, Remote Desktop) and connected from my main PC. I later renamed the client to `LAB-CLIENT01` and restarted, after which the router gave it a new address (192.168.1.23 to .26), so the connection dialog needed updating.

   ![Remote Desktop Connection dialog](../images/002-01-rdp-connection-dialog.png)

3. Created `testuser1` (a standard user) with `net user testuser1 <password> /add` and checked it exists.

   ![net user listing on LAB-CLIENT01](../images/002-02-net-user-list.png)

4. A standard user is **not allowed to connect over Remote Desktop by default**, so I added `testuser1` to the *Remote Desktop Users* group from an elevated Command Prompt (my first attempt returned "Access is denied", and changing a group needs an elevated prompt).

5. Checked that `testuser1` really is a standard user: trying to run Command Prompt as administrator asks for an administrator's password.

   ![UAC prompt asking for an admin password](../images/002-03-uac-standard-user.png)

   ![whoami returns lab-client01\testuser1](../images/002-04-whoami-testuser1.png)

> The lab passwords are throwaway and are redacted in the screenshots.

## Fault 1: User forgot their password

- **Reported symptom:** "I've forgotten my password and can't log in."
- **Date:** 16 Dec 2026
- **What I checked:** connected as `labadmin`, confirmed the account exists with `net user`, and confirmed the old password is rejected when connecting as `testuser1`.
- **Cause:** old password not known or accepted by the account.
- **Fix:** from an elevated Command Prompt as `labadmin`, set a new password with `net user testuser1 <new password>`. The command returned "The command completed successfully."

  ![Password reset in an elevated Command Prompt (password redacted)](../images/002-05-password-reset.png)

- **Check the fix:** the old password is now refused...

  ![Logon with the old password refused](../images/002-06-old-password-refused.png)

  ...and the new password signs in. `whoami` returns `lab-client01\testuser1`.

  ![Signed in as testuser1 with the new password](../images/002-07-new-password-works.jpg)

- **Follow-up I would do on a real ticket:** verify the caller's identity before resetting, give the password by a secure route, and force a change at next logon (`net user testuser1 /logonpasswordchg:yes`). I did not test the forced change in this lab.

## Fault 2: Printing fails with "unexpected configuration problem" (0x800706ba)

- **Reported symptom:** "I can't print. It says my printer has a configuration problem."
- **Date:** 16 Dec 2026
- **How I created the fault:** stopped the Print Spooler service with `net stop spooler`.
- **Reproduced it as the user:** Notepad, File, Print showed "Your printer has experienced an unexpected configuration problem. **0x800706ba**" and the Print button was greyed out.

  ![Print dialog showing error 0x800706ba](../images/002-09-print-error-0x800706ba.png)

- **Diagnosis:** the error code 0x800706ba means "The RPC server is unavailable". Printing depends on the Print Spooler service, so I checked it instead of the printer's settings. `sc query spooler` showed `STATE: 1 STOPPED`.

  ![sc query spooler: STOPPED](../images/002-08-spooler-stopped.png)

- **Fix:** `net start spooler` ("The Print Spooler service was started successfully"), then `sc query spooler` showed `STATE: 4 RUNNING`.

  ![Spooler started and running](../images/002-10-spooler-restarted.png)

- **Confirmed:** back as `testuser1`, the print dialog has no error and Print is available again.

  ![Print dialog working](../images/002-11-print-working.png)

- **Note for the user:** the message blamed the printer's configuration, but the real cause was a stopped service. A standard user cannot restart a service, which is why this needs a technician. If it kept stopping, I would look at the service's recovery options and the System log in Event Viewer.
