# Magnis Transfer Bot v4.4
- Optional private mobile bridge (separate Cloudflare Worker, role authentication and AES-256-GCM messages).
- Android app supports barcode scanning, product name/PLU search, warehouse/reason selection and explicit confirmation.
- Phone transfers use posted 1C documents with receipt confirmation left to the destination warehouse. Phone write-offs use the configuration's write-off reason catalog.
- Mobile writing is OFF until explicitly enabled locally in Windows. Telegram's existing draft workflow remains unchanged.
- Durable document IDs, current stock/lot checks, post-state checks and no blind retries.
- Improved name matching, reordered words, Cyrillic/Latin and bounded approximate matches.
- 127 tests passed; one Windows-only test skipped. APK signature/packaging, relay mock and delta integrity verified. Live 1C posting and physical-phone camera testing remain to be done on a test database/device.
