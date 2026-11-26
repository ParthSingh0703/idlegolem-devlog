# Changelog

Newest first. Versions are the desktop and Android app.

## 26 Nov 2026: cactus farm builder (admin, in testing)

**A bot that builds cactus farms.** You give it three corners of the bottom layer and where the
dirt, sand and cactus shulker boxes stand, and it builds the farm layer by layer:
- Dirt in a snake across the rows, sand on every other block, then cactus on the sand. Each
  phase can be switched on or off, so a half-built layer can be finished from where it stopped.
- It walks the rows with small jumps, refills from the shulker boxes as it goes, and puts
  leftovers back, except the cactus the next layer will need.
- Quick cactus placements that the server silently drops are caught and redone the careful way,
  so no spot is left empty.
- Teleport the bot onto a higher layer and press Start: it works out which layer it's standing
  on and carries on there. The farm's details are saved, so nothing has to be typed in again.
- The Build tab has a sketch that shows which block or box each set of coordinates is for, and
  a single Start button with a short checklist.

## 25 Nov 2026

- **Water that behaves like the game.** The physics library pushed a bot in shallow water at full
  strength, the way the game worked before 1.13. At the thin end of a stream, next to a farm's
  collection hoppers, the server corrected the bot every tick even while it stood still. The
  current is now worked out the way the game does it.
- **Anti-AFK can keep to the floor it stands on**, walking only on the connected blocks of the
  same kind, so it never steps off a platform or into a hopper line.
- **Auto right-click** on the Move screen: every 4 seconds where the bot is looking. Anti-AFK
  waits while it's on.
- Spawner job: when a shulker box is full, it waits a minute with the box open so a hopper can
  drain it, then puts the rest in.

## 24 Nov 2026: 1.4.0

- **No more pullbacks on 1.21.11.** The server's anti-cheat kept snapping walking bots back. The
  cause was a handful of small differences between the bot library and the real client: the head
  turn and the key presses went out in the wrong order around the movement packet, a server
  correction wrongly marked the bot as in the air, newer velocity packets were scaled wrongly,
  and speed effects were ignored. All fixed.
- **Answers the server's AFK check**: it reads the code from the check's menu, clicks it in,
  and leaves the AFK area.
- **Lag fix**: mobs and players that went out of view were never forgotten, so after hours the
  app slowed down. They're now dropped after 10 seconds.
- Fixed a duplicate connection when a bot was stopped and started again during a reconnect.

## 17 to 21 Nov 2026

- Spawner job: several items per spawner, each into its own shulker box, taken out in loads one
  item at a time, and Sell All only once every listed item is out.
- Android: an adaptive launcher icon, so the art fills the icon shape.
- The update bar is one compact row on phones.

## 16 Nov 2026: 1.3.0

- The map and movement are available to everyone, with a simpler Move screen: a walk joystick
  and a look joystick.

## 16 Nov 2026: 1.2.0 (in testing)

**Spawner automation.** Some servers have "virtual" spawners that keep their drops in a
storage menu instead of on the ground. The new spawner job empties them on a timer:
- Each rule names a spawner, the item to keep and a shulker box colour, for example iron golem
  → iron ingots → light gray box, every hour.
- The bot opens the spawner's storage, shift-clicks out only that item, puts it in the box,
  then presses Sell All so the spawner fills up again.
- It never walks. Everything is clicked from where the bot stands, and anything out of reach
  is reported instead of walked to, because walking can trip the server's movement checks.
- It remembers each spawner's and box's exact position. Some servers hide blocks from clients,
  and clicking the saved spot still opens them.
- Every menu step retries a few seconds later if the server drops the click. Each spawner has
  its own Run / Retry button, and its own timer that survives disconnects and restarts.

**Map and movement.**
- A top-down map of each bot's surroundings on the Move screen: terrain colours, caves when
  underground, nearby players and mobs, and the bot's heading. Click a block to walk there.
- Draw an anti-AFK path on the map, up to 16 points. The bot walks it and back every few seconds.
- If a bot is kicked while walking, it holds still after rejoining until you resume movement.

**Admin features from Discord.** The newest features show only for admins, decided by your
role in the Discord server. The license server checks roles hourly and signs the result into
each app's plan pass.

## 16 Nov 2026: 1.1.0

- **Update notices**: an admin runs `/release` in Discord. It posts in #announcements, and
  every older app shows an "Update available" bar with a download button within 5 minutes.
- **Downloads** from Cloudflare R2 through personal, short-lived links, with usage caps for cost control.
- **Custom plans** for single users, and DMs when a plan changes or is about to end.
- **Invite-only sign-in**: only members of the Discord server can use the app. The sign-in page
  names the Discord account you used, so a wrong-account sign-in is easy to spot.
- **Per-bot SOCKS5 proxies**: a bot connects from the proxy's IP and never falls back to a
  direct connection. Includes a setup script for a cloud VM proxy.

## 15 Nov 2026

- **Android app**: a standalone APK with its own Node runtime, the full dashboard in a WebView,
  and a foreground service so bots keep running with the screen off.
- **Phone layout**: side drawer for pages and bots, bottom-sheet dialogs, fitted tabs.
- **Accounts and plans**: Discord sign-in, plan limits (bots, devices, bot-hours a day),
  Discord slash commands for admins, all on a Cloudflare Worker with a D1 database.
- **Inventory**: real item icons, including 3D block icons.
- **Auto-reply** recognises the server's private-message format.

## 14 Nov 2026

- **First version**: a dashboard to run many bots, with chat, inventory, clickable server menus
  and an in-game builder.
- **Automation**: join, death and repeat steps; whisper auto-replies; a "player nearby" alert;
  schedules; Discord webhook alerts; backup and restore.
- **Desktop app** (Electron) for macOS and Windows: tray icon, splash screen, encrypted saved
  passwords. Release builds are bundled and obfuscated, and fail if anything slips out of the bundle.
