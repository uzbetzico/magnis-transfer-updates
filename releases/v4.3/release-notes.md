# Magnis Transfer Bot v4.3

- Windows Task Scheduler boot mode (same authorized Windows account, password logon, least privilege), no interactive login required after setup.
- Headless process with supervisor lifetime; read-only 1C readiness check and admin Telegram startup notice after successful polling.
- Server mode disables ordinary sign-in startup. Manual stop and updates wait for ongoing 1C operations; versioned boot launcher follows activated updates.
- Existing settings, order database and custom emoji files are retained. No third-party Python installation.
- 120 unit tests passed, 1 Windows-only test skipped; native packaging and exact v4.2 delta reconstruction tested. Live Windows server reboot still requires local verification.

Update from v4.2 with Update. First enable Server Mode on the target PC from the dashboard opened as administrator under the same account; enter the Windows account password locally (not PIN or 1C credentials). Stop the previous bot instance before switching computers.
