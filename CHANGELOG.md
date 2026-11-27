# Changelog

Newest first. Versions are the desktop and Android app.

## 27 Nov 2026: 1.6.0

### Getting out of the AFK area

**The problem.** Some servers move a player who seems idle into a closed AFK area. They can do
it every couple of minutes, and they don't care whether the bot is moving. Small steps, a
crouched shuffle, stepping off and back, and switching hotbar slots were all tried live. None of
them stopped it. A bot that got moved stayed in the box until someone noticed.

**The fix.** The bot gets itself back out. When it's moved, it tries the server's own return
commands first, then its home, and as a last resort walks out of the box. Once it's back on its
spot it carries on with whatever it was doing. This works the same with movement off or on.

### Jobs that pick up where they stopped

- **Spawner jobs resume.** A job that gets moved partway through now waits until the bot is back
  and continues from the same spawner and the same load. Before, a menu that the move closed was
  read as an empty storage, so the job skipped ahead and left items in the bot's inventory.
- **Walking to the spawner.** The bot now knows where each spawner and storage box is, so when
  one is out of arm's reach it walks next to it first, instead of failing at the edge of its range.
- **Movement off now means standing still.** With movement off, the bot stays on its block and
  only looks around now and then. Small shuffles didn't fool the server anyway, and on a farm a
  step to the side can walk a bot into a cactus.

### For admins

- Build alerts with sound when a farm build or area fill pauses, stops, or seems stuck.
- The cactus farm form takes the far corner of the area, and the app works out where the rows end.
- Building bots go and fetch potions when they run low, and a new job fills an area with stone.

## 26 Nov 2026: 1.5.0

### The Windows window that never opened

**What users saw.** The app was running: its tray icon was there and the bots kept playing.
But the window never appeared, not from the tray's Open item and not after launching the app again.

**How it was tracked down.**
- The app kept no log, so there was nothing to read from the user's PC. The cause had to come
  from reading the code and reproducing it.
- The desktop app is Electron, holding a single-instance lock: a second launch doesn't start a
  new copy. It quits straight away and asks the running copy to show its window. So every way
  of opening the app (tray Open, desktop shortcut, relaunch) ends in the same function in the
  running copy.
- That function only made a new window when it had no window at all. It never checked whether
  the window it held had been destroyed by the system. Calling methods on a destroyed Electron
  window throws `Object has been destroyed`, so the function failed silently every time. The
  bot server runs in the same process, so the bots carried on as if nothing had happened.
- To prove it, a small harness loaded the app's main process, destroyed its window, then fired
  the same "opened again" event a relaunch fires. On the old code it threw that exact error and
  no window came back. On the fixed code a new window appeared.
- Two other causes fit the same symptom and couldn't be ruled out without the user's machine.
  Some graphics drivers never draw an Electron window. And the bots run on the same thread as the
  window, so a busy start could keep the window from drawing. Both are handled too.

**The fix.**
- If the window is gone, a fresh one is made. Any failure while showing it is caught, logged,
  and retried with a brand-new window.
- If the window hasn't drawn within 20 seconds, the app writes a flag and restarts itself once
  with hardware acceleration off. Later starts keep it off.
- The bot server, about 25 MB of bundled code, now loads only after the window has drawn (or
  after 5 seconds at most). The window shows immediately, and loading the bots can't hold it back.
- A window left off every screen, for example after a monitor was unplugged, is moved back to the middle.
- A small `main.log` in the app's folder records each start, window creation and drawing, page
  crashes (the page reloads itself), GPU process crashes, and any stretch longer than 2 seconds
  when the app was too busy to respond. The next report can be answered from the log.
- The tray menu has **Open in browser**, which opens the same dashboard in the normal browser
  in case the window still won't show.
- Tested on a Mac with a separate profile and an empty data folder, so no real bots started:
  a normal start, a second launch, a start without the GPU, and the destroyed-window case.

### Walking bots carry on after a reconnect

**The problem.** Bots that walk for anti-AFK had stopped walking on their own. Their status said
"held". Earlier, a rule was added that a bot kicked while walking stands still after it rejoins,
so a server that kicked it for movement wouldn't kick it again right away. But the rule also
caught plain disconnects, such as a server restart in the middle of the night. The hold was
saved with the bot's settings, so it stayed through app restarts and reinstalls until someone
pressed Resume.

**The fix.** The hold now ends by itself. Once a held bot is back in the game, a random wait of
2 to 3 minutes starts. When it's over, the hold is cleared and saved, so it doesn't come back
after a restart, and the bot goes back to its small steps. The wait counts from rejoining, not
from when it dropped, so a bot that comes back after hours offline still waits its 2 to 3
minutes. If it drops again during the wait, the wait starts over after the next rejoin. The
Move screen counts down, and Resume still starts it at once.

**Tested** with a fake bot and a fake clock: it is still holding at 1:59 and walking by 3:01. A
bot that was offline for 10 minutes is still holding right after it rejoins. On the live app,
three held bots each started walking between 2 and 3 minutes after they reconnected.

### Shipped quietly

1.5.0 went out without an announcement. The Mac, Windows and Android builds were uploaded to
storage, and an admin command set the new version, so every older app shows an Update
available bar within 5 minutes. The cactus farm builder below is in this version, shown only to
admins: the dashboard hides its tab and the server refuses its requests from everyone else.

## 26 Nov 2026: cactus farm builder (admin)

**A bot that builds cactus farms.** You give it three corners of the bottom layer and where the
dirt, sand and cactus shulker boxes stand, and it builds the farm layer by layer. Dirt, sand and
cactus are separate phases that can each be switched on or off, so a half-built layer can be
finished from where it stopped. It refills from the boxes as it goes. The Build tab has a sketch
that shows which block or box each set of coordinates is for, and one Start button with a short
checklist.

**How it works and the problems along the way.**
- **Route.** The farm is a grid of dirt with sand on every other block and cactus on the sand.
  The bot walks it in a snake, row by row, and climbs onto the next row with small jumps.
- **Missed cactus.** To be fast, the bot places cactus with quick clicks, without turning its
  head first. Now and then the server silently ignored one, and the bot moved on as if it had
  landed, leaving an empty spot. Now each quick click is confirmed by the server showing the
  block. If it doesn't show up within a few ticks, the bot stops, turns to face the spot, and
  places it the slow, careful way. Tests drop the 1st, 2nd or 3rd quick click on purpose and
  check every spot still ends up with a cactus.
- **"Box is full" when it wasn't.** While a storage box is open, the bot library only updates
  the bot's own inventory after the box is closed. The put-away code counted from that stale
  copy and reported a full box that still had room. It now counts from the open box's own view
  of the slots, and says "full" only if items are really left over after it tries.
- **Cactus kept for the next layer.** Leftover cactus used to go back into its box at the end
  of a layer, only to be taken out again for the next one. Up to a stack is now kept.
- **Teleport and carry on.** Teleport the bot onto any higher layer and press Start: it works
  out which layer it's on from its height above the first one, and builds that layer. The
  farm's blocks and boxes are saved, so nothing has to be typed in again.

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
