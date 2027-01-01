# Dead Broke

An original first-person arena party game that runs in the browser. Twelve small maps, up to four players on one screen or online rooms with friends, bots, and two modes:

- **Wager:** bow, knife shooter and throwing axes. Kills earn coins, and an axe hit wipes them out.
- **Weapon ladder:** 15 weapons, one kill each, fists last.

Plays with Xbox, PS5 and PS4 controllers or keyboard and mouse. Graphics presets: Ultra, High, Medium, Low and N64. Controls are listed in the game's Controls tab.

**Online:** choose Play with friends, make a room, and share the QR code, link or five-letter code. Phones can play by touch. The player who makes the room hosts the match, so the match ends if they leave.

Using a phone as a controller for another screen only works in the version of the game hosted on Claude.

Everything is in `index.html`. It loads three.js, PeerJS and a QR code library from jsDelivr, so it needs an internet connection. Online rooms use PeerJS's public service to introduce players, and all-time stats are kept in a Supabase database.
