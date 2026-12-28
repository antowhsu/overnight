# Privacy

*Overnight for Mac and Overnight Remote for iPhone. Last changed 28 December 2026.*

**Overnight collects nothing about you.** It has no accounts, no ads, no analytics and no tracking, and nothing is sold or shared.

## What the iPhone app keeps
- For each Mac you add: its name, and a secret that lets the two recognise each other. They stay in this iPhone's keychain until you remove the Mac.
- Whether each Mac's screens were on or dark when the iPhone last heard from it, for the widgets. This is in the keychain too, without the Mac's name.
- The camera is only used to read the code your Mac shows. No picture is kept or sent.

## What travels between your iPhone and your Macs
The names of the iPhone and the Mac, whether the Mac's screens are on, dark or about to go dark, whether it's locked, and your orders to go dark or wake.

If you added the Mac with a code, you can also change Overnight's settings from the iPhone. The Mac sends them while the iPhone app is open. They include the names of its monitors, its open apps and your other paired iPhones, its time zone, and when it was last dark and what woke it. Your changes go back to the Mac. The iPhone shows all this but doesn't save it.

There are two ways for messages to travel:

- **With a code:** through a relay that Overnight's developer runs at Cloudflare. Messages are encrypted from end to end, so the relay can't read them, and it doesn't store them. To pass them on and to stop abuse, it has to handle your internet address while you're connected. Overnight keeps no record of it. Cloudflare handles it as described in [its privacy policy](https://www.cloudflare.com/privacypolicy/).
- **With iCloud,** in versions that offer it and if you switch it on: through your own private iCloud space, which the developer can't see. [Apple's privacy policy](https://www.apple.com/legal/privacy/) applies. Switch it off on a Mac, and that Mac's notes are deleted. The settings never go this way.

## What the Mac app does
- It keeps its settings, a log, when it was last dark and what woke it, which AI agents worked and when, if you connect any, and the secrets of paired iPhones on the Mac. None of it is sent anywhere, except to your own iPhone as described above.
- Once a day it asks GitHub whether there is a new version. GitHub then sees your internet address. You can switch this off in Settings.

## Removing everything
Remove your Macs in the iPhone app and your iPhones in the Mac app, then delete both apps. There is nothing else to delete.

## Questions
Write at https://github.com/antowhsu/overnight/issues. That page is public, so leave out anything private.
