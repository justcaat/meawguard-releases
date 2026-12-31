<p align="center"><img src="images/banner.png" width="100%" alt="Miu's island over three wallpapers: music, tasbih and prayer times"></p>
<h1 align="center">Miu</h1>
<p align="center">A network guardian for Windows: see how much internet every program uses, and stop any of them with one click.<br>With a small island at the top of the screen, and a pixel cat in it.</p>
<p align="center"><a href="../../releases/latest"><b>⬇ Download</b></a> · <a href="README.md">العربية</a> · <a href="CHANGELOG.md">Changelog (Arabic)</a></p>

![Dashboard](images/dashboard-en.png)

> **State: 3.18, early.** Expect rough edges. The program used to be called meawGuard. Tell us about problems in [Issues](../../issues).

## What it does

**It measures.** Every program's speed now, its use today and this month, and a history you can open hour by hour.

**It controls.** Block a program or a site, limit speed, or cut everything off with the emergency button. Gaming Mode calms the rest while you play, and automations do all of this at the times or on the conditions you choose.

![Applications](images/applications-en.png)

**The capsules** along the bottom show speed, ping, the clock, blocks and today's use. Point at one and its panel opens.

![Capsules](images/capsules-en.png)

**The island** stays at the top of the screen even when the window is closed. Its cat reacts to your network. Its light changes with what is going on. Point at it and it opens on the cat and your day at a glance (or on cards you arrange yourself), with more pages below: prayers with a log, tasbih, Quran radio, music with lyrics, countdowns, notes, a typewriter, clipboard history, a file shelf, screen time, messages, a translator and widgets. You choose which ones show.

![The island's first page](images/island-home-en.png)

**Discord.** In a call, see who is talking, mute yourself and leave. When a friend sends you a direct message, answer from the Island without opening Discord. **Limited for now:** until Discord approves the program, only accounts invited to test it can connect.

![A Discord call](images/island-call-en.png)

**Home network.** See the devices connected at home. Pausing a device or counting its use depends on your router.

**Yours.** Eight colours, light and dark, springy or calm motion, and a search over every setting. Arabic, English and French.

![Settings](images/settings-en.png)

## Getting it

Download `meawGuardSetup` from the [latest release](../../releases/latest) and run it. Windows 10 or 11, 64-bit. The file has no commercial certificate, so SmartScreen may warn you.

Later versions arrive by themselves. The file keeps its old name so that existing copies go on updating. Each version is signed with the program's own key and the program refuses anything else. You can turn automatic updates off.

## Privacy

- Your measurements and history stay on your PC. There is no account.
- Clipboard history and screen time are on from the start and stay on your PC. The clipboard is encrypted and skips what a password manager marks as secret, but a password copied from elsewhere is kept. Both can be turned off.
- Messages shows notifications only from the programs you pick, after you allow it in Windows, and does not store them.
- Discord is off until you connect it and agree in Discord. The program sees who is in the call and who is talking, never what is said, and reads the notifications Discord shows you without saving them. Your reply goes out through Discord's official library, which sends Discord data about its own use. Disconnecting deletes the sign-in.
- Quran radio connects to the station you choose, only while it plays.
- The translator sends the text you type in it to MyMemory.
- Off until you turn them on: lyrics (lrclib.net), weather (MET Norway), the cloud assistant (Anthropic) and country lookup (rdap.org).
- The speed test connects to Cloudflare when you, or an automation you made, run it.
- The program measures ping, and asks GitHub about once an hour whether there is an update.

## Known limits

- Blocking and speed limits need the program to run as administrator.
- Not every song has lyrics, and word timing inside a line is an estimate.
- A mute set from Miu in a Discord call ends when Miu closes. Ringing calls are answered in Discord.
- The file shelf does not convert Word files.
- Control of home devices has only been tested against a simulation, and is off until you turn it on.
- Automatic updating is new. If a version does not arrive, download it here and install it over the old one.

Pictures are from demo mode: the numbers, devices and songs are not real.

© justcaat. Free to download; the source is not published.
