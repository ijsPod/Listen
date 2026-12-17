# Newest song redirect

The QR code points to this page. It counts the scan, then sends people straight to the song. On Android, YouTube links open in the YouTube app.

## Change the song (works on a phone)
1. Open this repo on github.com and tap `index.html`.
2. Tap the pencil (Edit) icon.
3. Find the line `var SONG = "..."` under "CHANGE THE SONG HERE" and paste the new link between the quotes.
4. Tap **Commit changes**.

New scans go to the new link within about 10 minutes. Nothing needs reprinting.

## Scan stats (GoatCounter, ziq.goatcounter.com)
Every scan sends three counts. Nothing personal, no location prompt, and the IP address is never kept or passed on.
- **/scan** (Pages list): total scans.
- **language: …** (Events): the phone's language setting, e.g. ko-KR, zh-CN, en-US. Best sign of where someone is from.
- **network: …** (Events): the phone's carrier or Wi-Fi provider and its country, e.g. SK Telecom (KR), China Mobile (CN).

The network lookup waits at most half a second (`LOOKUP_WAIT` in index.html), then goes to the song anyway.
