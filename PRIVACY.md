# Privacy

How ED Voice handles your data. This notice ships with the app (**About → Privacy**) and is published with each release.

## In short

ED Voice runs on your PC. It has no account, no telemetry, no analytics and no ads. Your chat and your game data never leave your computer.

## What ED Voice reads

- The files Elite Dangerous writes for third-party tools, in `Saved Games\Frontier Developments\Elite Dangerous`: the **journal** (chat messages and game events), **`Status.json`** (your ship's state) and **`Cargo.json`** (what is in your hold). ED Voice only reads them and never changes them. At start it reads the current game session's journal, to know who and where you are. If the game lists open missions you accepted in an earlier session, it also searches the journals of the last 14 days for those missions, to know where they lead. Each older journal is also read once for your scans of bodies with high gravity.
- Nothing else on your PC.

## What ED Voice keeps on your PC

- **Settings** and your **Commanders list** (the commanders you chat with, their voices and how their names are spoken), in `%APPDATA%\EdVoice`. Commanders are added when you exchange direct messages, or when they write in wing or squadron chat; you can remove them, or switch this off, in **Voices…**.
- The **voice model** and the **phrase cache**, in `%LOCALAPPDATA%\EdVoice`. The cache keeps the audio of phrases that repeat, such as station and NPC messages and alarms, so they play instantly. It never keeps other commanders' messages. Its size is limited in **Settings → Phrase cache**, where you can also clear it.
- In the settings, what your ship learns about you from the journal: your **fleet carrier** (its id, name, callsign, location and last reported balance) and the **population of your home system** on your last visit, to greet you there.
- A short list of the **bodies with high gravity** you have scanned (the game's numbers for the system and body, and the gravity), in `%LOCALAPPDATA%\EdVoice`, to warn you when you approach one.
- Chat messages are shown while ED Voice runs and are **not saved**. Clearing the feed or closing the app removes them.

## When ED Voice uses the internet

- **Downloading the voices**, once, when you click **Download voices**: from the official [sherpa-onnx release on GitHub](https://github.com/k2-fsa/sherpa-onnx/releases/tag/tts-models).
- **Checking for updates**, when ED Voice starts (if switched on in **Settings → Updates**) or when you check by hand: it asks GitHub for the published releases of ED Voice and, if there is a newer version, downloads it from there. No account and no information about you or your game is sent. As with any website, GitHub sees your IP address; [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) applies.
- **What's new** opens the release notes in your web browser.
- The **installer** may download the .NET runtime from Microsoft if it isn't installed yet.

Speech is generated **on your PC**: no text or audio is sent anywhere.

## Removing your data

Uninstalling ED Voice (**Settings → Apps → Installed apps → ED Voice → Uninstall**) removes the app, the voices, the phrase cache and the list of bodies. Your settings and Commanders list stay in `%APPDATA%\EdVoice`, so a reinstall remembers them; delete that folder to remove them too.

## Questions

Open an [issue](https://github.com/Miretica/ed-voice-releases/issues) on the ED Voice download page.
