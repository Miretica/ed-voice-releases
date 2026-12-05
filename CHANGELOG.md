# Changelog

All notable changes to ED Voice for players are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.0] - 2026-12-05

### Added
- **Exploration assistant:** your ship tells you what your scans found, the moment you scan it: Earth-like, water and ammonia worlds and terraformable bodies, by their full type (*"Earth-like world: A 3. No discovery on record."*, *"Terraformable high metal content world: A 1."*), metal-rich worlds and class 2 gas giants, biological signals, how many bodies an unpopulated system has, finished surveys and surface maps with the kinds of life found, every organic sample you collect (*"Tussock Test: second sample collected."*), and a warning when you approach a body with high gravity, also one you scanned in an earlier session. Signs of life are announced even in a fight. Choose *Off*, *Minimal*, *Balanced* (the default) or *Detailed* in **Settings → My ship**.
- **Combat report:** when a fight is over (you leave, or it has been quiet for 3 minutes), your ship says how many kills you made and what they earned: *"Combat report: 5 kills, 184,000 credits in bounties."* It adds your hull if it was hit.
- **Docking report:** shortly after docking, your ship says what matters there: missions you can complete (also those accepted in an earlier session or before a crash), a damaged hull, and low fuel. If there's nothing to report, it stays silent.
- **Mission cargo:** your ship checks your hold against your missions. After docking: *"Unload 96 Beer to complete a mission."*, *"Unload 60 Beer for a mission; it needs 36 more."* or *"A mission here still needs 96 Beer."* Before you leave with cargo still waiting: *"Mission cargo not loaded: 96 Beer."* For loads larger than your hold, it counts what is delivered, what is left, and at least how many trips remain. With many missions it stays one short sentence, and a card that isn't spoken lists each of them.
- At the end of a plotted route of three or more jumps, the arrival report starts with *"Destination reached"*.
- The combat and docking reports can be switched off in **Settings → My ship**.
- **Home system:** set it in **Settings → My ship** (or with *Set current system*). Your ship says *"Heading home to …"* and welcomes you there with how its population has grown since your last visit, and only the warnings that matter.
- **Fleet carrier:** dropping at your own carrier, your ship welcomes you as its captain (*"Welcome back, Captain. The … is honoured to receive you, Commander …"*), with a short *"Welcome back, Captain."* when you return while hauling.
- **Friends:** your ship tells you when a friend comes online (*"Commander Test Pilot is online."*) or goes offline, and about friend requests. A quick relog says nothing. Switch it off in **Settings → My ship**.
- **Shipyard:** swapping ships, your ship welcomes you aboard with its jump range and cargo (*"Welcome aboard the Test Lady. Jump range 27 light years, 256 tons of cargo."*), and mentions a damaged hull or a rebuy you can't cover. Buying a ship: *"Congratulations, Commander. Your new Adder is ready."* A ship you transferred: *"The Test Lady has arrived at Test Port."* Switch it off in **Settings → My ship**.
- **Fleet carrier in the status bar:** its name, callsign and balance; hover for what's available, where it is and when the balance was read. A balance from before your current session is shown in italics with its date, since upkeep and trades change it unseen; opening carrier management updates it.
- **Settings → My ship:** a ▷ button next to *My name spoken as* plays how your ship says your name.

### Changed
- **Your ship's computer has its own sound:** an internal cockpit system rather than a radio, warm and full with a faint metallic tint (*Cockpit*, the default). Choose *Synthetic* for a clearly artificial voice, or *Clean* for the voice as before, in **Settings → Speech and alarms → Ship computer**, with a ▷ preview. Its spoken alarms sound the same.
- **The greeting tells you where you are** (*"You are docked at Test Port in your home system, Test System."*, *"… at your carrier, the Test Lady, …"*, *"You are on foot in …"*) and now comes once you are in the game, not during the loading screen.
- The combat report also follows a fight with a single kill (*"Combat report: 1 kill, 185,000 credits in bounties."*), so you always hear what it paid.
- The game's channel notices (*"Entered Channel: …"*) are no longer shown or read aloud. Switch them back on in **Settings → Appearance**.

### Fixed
- The status bar shows the right system after jumping aboard a fleet carrier.
- Large numbers are read as one number: *"three hundred ninety nine thousand two hundred thirty credits"*, not *"three hundred ninety nine, two hundred thirty"*; billions are no longer read digit by digit.
- Bounty amounts are read correctly on PCs that write numbers like 9.000.000.
- Class II gas giants are shown as the game writes them; the voice still says *"class 2"*.
- **My name spoken as** now changes only how your ship pronounces your name; the chat shows it as written.

## [0.3.0] - 2026-11-30

### Added
- **Privacy notice** in **About → Privacy**: what ED Voice reads, what it keeps on your PC, when it uses the internet, and how to remove your data. Links in the About pages can now be clicked.
- **Updates:** ED Voice checks for a new version when it starts, downloads it in the background (usually just a small download) and installs it when you close ED Voice, so it never interrupts a flight. A banner says when a new version is ready, with **What's new** and **Restart now** to update straight away. Check by hand with **⋮ → Check for updates**, or switch the automatic check off in **Settings → Updates**. Only whether a newer version exists is asked from GitHub; nothing about you or your game is sent. From this version on: if you have 0.2.0 or older, install this version once by hand.
- **Stereo:** voices are spread between left and right, so several are easier to tell apart: your wing on the left, squadron and direct messages a little left, stations on the right, and every other pilot in a spot of their own that never changes. Your ship's computer and alarms stay in the centre. Choose *Off (mono)*, *Narrow* (the default) or *Wide* in **Settings → Speech and alarms**, with a preview. Best with headphones.
- **Radio sound:** messages from stations, NPCs and other commanders now sound like a radio transmission that opens and closes with a soft hiss. Stations, military, civilians, criminals and commanders each sound a little different; your ship's computer and alarms stay clean. Choose *Off*, *Light* (the default: a clear radio with a little hiss) or *Immersive* (a narrower, rougher radio with more hiss) in **Settings → Speech and alarms**, with a preview.

### Changed
- ED Voice shows its logo the moment you start it, until the voices are ready (a few seconds); the window opens behind it meanwhile. Messages that arrive in that time are shown and spoken as soon as the voices are ready.
- When your ship reports danger and the cause is unknown, the alert is calmer: *"Yellow alert. Cause unknown. Stay alert."* instead of *"Danger nearby."*, and the card says "Unknown threat" rather than "Unknown ship", since it may be heat or a scan rather than a ship.

### Fixed
- Overcharged supercruise (SCO) no longer raises a yellow alert with an "Unknown ship" when your ship heats up (the game reports danger at about 80% heat, before overheating).

## [0.2.0] - 2026-11-28

### Added
- **Your ship reports its condition:** *"Shields down!"* when your shields are shot down (and *"Shields online."* when they return), *"Warning: overheating."*, *"Reboot complete. Main engines repaired."* and *"Fuel low."*. Silent running and the start of a reboot are shown as cards. Switch it off in **Settings → My ship → Ship status**.
- **Signal sources:** when you drop into one with a threat level, your ship says it from threat 3 (*"Caution: threat level 5. Power Convoy Distress Signal."*); lower levels are shown as a card.
- **Commanders list:** commanders you've had direct messages with (sent or received), and those who write in wing or squadron chat, are added automatically the first time. Each of these three rules can be switched off in **Voices…**. The list is sorted by name and isn't synced with your in-game wing or squadron.
- **Add a commander from their message:** the person icon on a message from a commander who isn't in your list opens a small floating editor under the button: pick their voice (with a preview), how to pronounce their name, and **Add commander**. For commanders already in your list, the orange wave icon opens the same editor to change the voice or remove them.
- **Live feed and review:** the chat follows new messages while you're at the bottom. Scroll up to read older messages and the feed holds still; a pill at the bottom says how many messages arrived meanwhile (*1 new message*, *7 new messages*, *99+*), in amber with a warning count when warnings came in and in red with *n critical* when something critical did. Click it, or scroll back down, to follow the feed again. The feed also holds still while the commander editor is open and continues afterwards.
- **Every message shows its speech:** a button by the time shows whether it's *queued* (clock), *being generated* (spinner) or *speaking* (stop: click it to stop only that message). While a message is spoken, an orange progress bar runs along the bottom of its card, with the time played and its length. Afterwards the button plays the message again, also for messages that weren't read aloud.
- **Important messages:** messages from commanders in your list, and all direct messages, are spoken before anything else.
- A short **radio tone** announces an important message the moment it arrives. It doesn't repeat during a quick back-and-forth, and can be switched off in **Settings → Speech and alarms**.
- Other chat **fades down** as soon as an important message arrives, and back up a few seconds after the conversation goes quiet.
- **Crowd voices:** choose which voices commanders outside your list may get (**Voices… → Voice pools**). The same commander always gets the same voice, and changing the list only moves a few commanders.
- **Crowd chatter** (experiment, off by default): in busy systems, two crowd messages may play at the same time, like a crowded station.
- NPC messages show whether they are meant **for you** (**→ Me**) or are just talk **nearby** (**→ Nearby**). Being scanned or interdicted updates the cards of the ship that did it, even ones already shown.
- A **death icon** marks a ship's last words before it blows up.
- Hover over an NPC's icon or label to see its exact role, such as *Military: Bounty hunter*.
- **Threat alarm:** when a ship turns hostile (a pirate scanning your cargo or demanding it, a hunter that found you, an interdiction, an attack), a red-alert klaxon sounds and your ship tells you who it is and what they're doing, before anything else is spoken. Bounty hunting and conflict zones don't set it off. It can be switched off in **Settings → Speech and alarms**.
- **Threats panel** on the right (its text follows your message text size), with clear cards: name and level, what the ship is doing, its ship, rank, legal status and bounty, and bars for its shields and hull once you target it: every hostile ship in red, updated as you learn more: when it starts attacking, its ship, rank, bounty, shields and hull once you target it, and when it is destroyed. Ships that may be dangerous (criminals nearby, Powerplay agents, wanted ships you target) are listed in yellow, so you see everyone who could be involved; a red alert also says how many there are.
- **Yellow alert:** a soft chime and a short warning when a Powerplay agent spots you, or your ship reports danger with no known cause. It can be switched off separately in **Settings → Speech and alarms**.
- Interdictions are announced the moment they start, not when they are over.
- **Scans panel** below it: recent scans of your ship (the last 3 minutes), with who most likely scanned you, their ship and bounty. A pirate's scan shows up the moment it starts, about 10 seconds before the game reports it finished. Scans by hostile ships are marked.
- Both panels are cleared when you leave: supercruise (in or out), jumping, docking or undocking.
- **My ship** voice for the alarms and your ship's computer, chosen in **Voices… → Voice pools**.
- **Your ship talks:** it greets you when the game starts (or when another commander logs in), tells you where you're jumping, with a hint when the star can refill your tank or is a neutron star or white dwarf, and reports each system you arrive in: security, controlling Power (yours or a rival's), state such as boom, conflicts, and dangers like pirate attacks or lockdowns. It also tells you about murders, bounties against you and your notoriety, including at login if you're notorious. Set it up in **Settings → My ship**, including a name for your ship's computer.
- Everything your ship says also appears as a card in the chat, with a ship icon.
- A cockpit-style status bar at the bottom shows your commander and squadron, your ship, balance, current system and its security, your Power and rank, and your notoriety and legal state, each with its own icon; in one row on a wide screen. Hover the name for your ranks and reputation.

### Changed
- Commanders who only write in system or local chat are no longer added to your Voices list. At a busy station that would have meant hundreds of names. They get a crowd voice instead.
- In busy systems, crowd messages that waited more than 15 seconds are skipped instead of being read out late. They still appear in the chat.
- NPCs are now sorted into five groups: **Stations, System, Military, Civilians and Criminals**. The card shows the group, and its color and icon. Police, navy, Powerplay security and bounty hunters are Military; pirates, hitmen and smugglers are Criminals; traders, miners, liners and other travellers are Civilians.
- Ships whose message doesn't say who they are (for example a pilot crying out as their hull fails) keep the group they had earlier in the session. Unknown pilots who are about to die count as Criminals, since that's usually who you're shooting.
- **Each NPC has its own voice:** every station and NPC pilot gets one voice from its group's pool, and keeps it. Choose the pools in **Voices… → Voice pools**, which replaces the Crowd voices and NPC types tabs. If you changed NPC voices before, they are added to the matching group.
- Default voices are better balanced: the crowd now has 4 female and 5 male voices, and each NPC group has a mix of female and male voices.
- **Calmer chat cards:** the sender's name, the stripe and the icon keep their colour, but ordinary message text is now light grey, so the feed stays readable when it's busy. Messages from threats stand out by their background: amber for a warning (a possible threat, or a pirate scanning your cargo or demanding it) and red for critical (a ship that is attacking you); a threat's dying words are marked as information. The header shows the sender, who they are talking to, the channel or group, and the time on the right.
- **A cleaner header:** a status shows what ED Voice is doing (*Listening*, *Speaking*, *Paused*, *Waiting for game*, *No journal*). Speech controls (**Speech ON/OFF**, **Stop speech**, volume) come first, then the message preferences, and **Clear feed** on the right. **Voices** and the **Settings** gear sit next to the status; **About** moved into the **⋮** menu.
- With **Show speech details** on, the details (cache or generation time) now appear inside each card, above the progress bar, instead of in a column next to it.
- **Settings, Voices and About now look like the main window:** the same headings, cards, quiet buttons and line-art icons (play to preview, a trash can to remove), one orange button for the main action, and *Close* in the same place everywhere. Settings has icons in its menu, a real message card as the text size preview, hints in empty name fields, and a status for the voice model. About shows the changelog as a readable document instead of raw text, with tabs like the Voices window.
- **Threats know Powerplay:** ships of a rival Power you target are listed as possible threats (the game's "Enemy"), even when they are Clean; ships of your own Power are friends. The escorts of a Power convoy ("Power Security Force") are recognised when they turn on you, and the ship you are fighting is taken as the attacker instead of an "Unknown ship".
- A threat that jumps away is marked **ESCAPED**; ships destroyed without a bounty (Clean Power ships) are recognised from your kill merits; a destroyed ship shows the **reward** you were actually paid.
- The last words of a pilot you targeted show who they really are (for example a rival Power ship, not an "assumed criminal"), addressed to you while you fight them.
- Scan cards say how long the scan took and where you were, suggest targeting nearby ships when the scanner is unknown, and show the next ship you target as the likely scanner.
- **Speech speed** moved from the Voices window to **Settings → Speech and alarms**.
- **Settings** is organized into pages with a menu on the left (Appearance, Speech and alarms, My ship, Phrase cache, Voice model, Diagnostics).
- The Settings and Voices windows always fit on the screen they open on: they move up when they would stick out, and a page scrolls when it is taller than the screen, with Close always visible.

### Fixed
- The legal state in the status bar is only red when it's bad (Wanted, Hostile, Warrant…): **Allied** is now green, illegal cargo and speeding amber.
- Overheating and a ship reboot no longer show up as an "Unknown ship" threat with a yellow alert.
- A scan that starts with the game's danger warning is shown once, as the scan, instead of also as an "Unknown ship" threat.
- Threat cards no longer show shield and hull bars: the game only reports them when you target a ship, so they didn't follow the fight.

## [0.1.0] - 2026-11-23

### Added

**Chat**
- Shows Elite Dangerous in-game chat live while you play: messages from other commanders, your wing and squadron, direct messages, stations and NPCs.
- Shows your own messages too, marked **You → ‹channel or commander›** and set slightly apart from incoming ones.
- Each message is a card: an icon on the left, then `[time] channel: From → To` with the sender type on the right, and the message text below.
- Colors follow Elite's comms panel: orange by default, yellow for direct messages, cyan for wing, green for squadron (bold for squad leaders, with a yellowish card), red for pirates and hitmen, blue for police and military, white for station and system notices.
- NPC messages are labelled by who sent them (Station, Police, Military, Pirate, Hitman, Trader, Miner, Smuggler, Escort, Liner, Civilian, System), each with its own icon.
- Only messages that arrive after ED Voice starts are shown. It follows the game automatically to a new session.

**Voices**
- Reads chat aloud with natural-sounding **Kokoro** voices that run entirely on your PC: offline, no account, and nothing is sent anywhere.
- 28 English voices, American and British, male and female.
- **Every commander gets their own voice** the first time they speak, and keeps it.
- Each NPC type has its own voice, for example a calm "station control", a gruff pirate or a formal police officer.
- **Voices** window: change the voice of any commander or NPC type, preview it, add commanders before they speak, and set the speech speed. Right-click a message and choose **Change voice…** to jump straight to its sender.
- **Spoken as**: set how a commander's name is pronounced.
- The voices are downloaded once on first start (about 350 MB), with progress shown. Until then the Windows voice is used.

**Understands chat**
- Reads chat shorthand as words: `o7` → "o seven", `CMDR` → "commander", `gg`, `ty`, `brb`, `lol`, credits and light years.
- Reads numbers, times (`20:00` → "twenty hundred") and decimals.
- Reads contractions correctly, also without the apostrophe (`what's`, `whats`, `dont`).
- Reads emoticons as words: `:D` → "ha ha", `XD` → "ha ha ha", `:)` and `^^` → "smile", `;)` → "wink", `:(` → "sad face", `:P` → "tongue out", `<3` → "love".
- Pronounces every word, including invented commander names, from its spelling. Nothing is skipped or spelled out letter by letter.
- Recognises Danish and Norwegian messages and reads them with matching sounds ("Rødgrød med fløde!").

**Speech**
- Speech starts as soon as the first part of a message is ready, so even long messages begin quickly.
- Repeated NPC phrases such as "Docking request granted." play instantly after the first time.
- Speech starts cleanly without cutting off the first word, also on Bluetooth and USB headsets.

**Controls and settings**
- Toolbar: **Read aloud** on or off, **NPC / system** messages on or off, **Say names** ("‹name› says: …"), volume, **Stop speaking** and **Clear**.
- **Settings**: message text size with a live preview, a size limit for the saved NPC phrases (with **Clear cache**), voice model status, and **Show speech details** for diagnostics.
- **About**: version, this changelog, license and third-party notices.

**Look and install**
- Dark, Elite-inspired design with an orange hexagon icon.
- Installer for Windows 10/11: installs for your user account without administrator rights, adds Desktop and Start menu shortcuts, and installs the .NET 10 Desktop Runtime from Microsoft only if it's missing.
- Uninstall removes the app, the downloaded voices and the phrase cache. Your settings and voices are kept.
- Privacy: ED Voice only reads the journal files Elite Dangerous writes for third-party tools, and never changes them.
