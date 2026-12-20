# Stat Watcher

Stat Watcher watches your Roblox window while you train in **Super Power Training Simulator** and messages you on Discord when something needs your attention. It can also keep a live count of your stats and track goals for you.

It only looks at the screen. It does not click, type or play for you. **It is purely a QOL tool that observes and reports back to you.**

## What you'll need
- Windows 10 or 11
- A Discord **webhook** or a Discord **bot** (or both)

## Setup
1. Download the ZIP and extract **all** of it. Don't run the app from inside the ZIP, and don't move `StatWatcher.exe` out of its folder.
2. Open `StatWatcher.exe`. The first start can take a few seconds. If Windows says it protected your PC, click **More info > Run anyway** (only for a copy from the official download link).
3. Pick how you want to get messages (details below):
   - **Webhook:** paste the **Webhook URL**. This is the easiest option.
   - **Bot:** fill in **Bot token** and **Channel ID**. You need a bot for the `!status`, `!ss` and `/goal` commands.
4. Paste your **Discord user ID** if you want to be pinged. It is required for commands.
5. Tick the stats you are training.
6. Set **Alert after (seconds)**. The default is 30 and the minimum is 5. **Recommended: 120 seconds.**
7. Choose any optional features, then click **Start**.

Keep Roblox open and **not minimized**. Other windows can cover it.

To change stats or features, click **Stop** first.

### Getting the Discord details
- **Webhook URL:** in Discord, open the channel's settings, go to **Integrations > Webhooks > New Webhook**, then **Copy Webhook URL**.
- **Bot token:** create an application in the Discord Developer Portal, add a bot, and copy its token. Invite it to your server with the `bot` and `applications.commands` scopes, with permission to view the channel, send messages, attach files and read message history.
- **Channel ID and user ID:** turn on **Developer Mode** in Discord (User Settings > Advanced), then right-click the channel or your name and choose **Copy ID**.
- Commands sent in a server channel also need **Message Content Intent** turned on for the bot in the Developer Portal. In a DM with the bot it isn't needed.

## What you get
If a ticked stat's popup isn't seen for your chosen time, you get a message. You also get one if Roblox closes, is minimized or can't be seen for that long.

## Stat tracking and goals
Turn on **Stat tracking** to get a live count of your stats.

1. Click **Start**, then open your stat menu (**M**) and wait about 5 seconds. Stat Watcher reads your real stats from it. You can close the menu afterwards.
2. From then on, it counts your gains as you train. It uses your training time, the game's gain speed for each stat, and the size of each gain from the popups. Counted values are shown with **≈**.
3. The **Next Aura** box on the left of the screen also refreshes your numbers whenever it is visible.
4. Open the menu again whenever you want a fresh, exact reading. Estimates can drift over a long session, so after about 30 minutes without a real reading the goal message reminds you to re-sync.

Good to know:
- Equip **one** item and train in **one** spot. If you switch equipment or area, the count so far is kept and the new gain size is used from that moment on.
- **Body Toughness** is counted for the training area. Push-ups are not tracked.
- If you restart the app, press **M** again so it starts from a fresh reading. Training done while it was closed can't be counted.

### The `/goal` command
Set a target and get a live tracker message in your channel:

`/goal target:10Qa`  
`/goal target:2.5Qi stat:Fist Strength`

- **target:** a number and unit, like `750T`, `10Qa` or `2.5Qi`. Units: K, M, B, T, Qa, Qi, Sx, Sp, Oc, No. Use `clear` to remove a goal.
- **stat:** optional. If you leave it out, it uses the stat you gained last.
- The tracker updates every 15 seconds with progress, gains to go and an estimated finish time.
- You get a **Goal reached** ping when you get there. If the stat isn't training for your alert time, you get a "not training" ping instead.
- Only the owner (the user ID you entered) can set goals. `/goal` needs a bot, **Stat tracking** on, and the stat ticked.

## Optional features
| Feature | What it does | At first |
|---|---|---|
| Attach screenshots to alerts | Adds a picture of the Roblox window | On |
| Quest finished alerts | Messages you once when a quest completes | Off |
| Stat tracking | Reads your stats and keeps a live count (see above) | Off |
| Gains and quest time estimate | Adds your last gain and time left to messages. The estimate needs a few minutes of progress | Off |
| Disconnect alert | Messages you when the disconnect box appears | Off |
| Blacklisted player alert | Messages you when the game reports someone from your blacklist is in your server | Off |
| !status, !ss and /goal commands | Lets you check on the app and set goals from Discord | Off |
| Hourly check-in | Sends a status message every hour | Off |
| Startup message | Confirms that watching has started | Off |

Turn on only what you need. The text-reading features use more CPU and memory.

## Commands
| Command | What it does |
|---|---|
| `!status` | Current status |
| `!ss` | Current status with a screenshot |
| `/goal` | Sets or clears a stat goal (see above) |

Commands need that feature ticked, the app running, a bot token, a channel ID and your user ID. Send them in the channel you set up. Wait about 60-120 seconds after Start before sending one. Replies can take about 15 seconds.

## Troubleshooting
- **"Discord connection failed":** a 401 means a bad bot token, 403 means the bot can't access that channel, and 404 means the wrong channel ID.
- **"Roblox is closed / minimized" or "No picture from Roblox":** open Roblox and un-minimize it. Covering it with other windows is fine.
- **A stat count looks off:** open the stat menu (**M**) for 5 seconds to re-sync.

## Privacy
- Messages and screenshots go from your PC through the Discord API to your Discord channel. Screenshots show only the Roblox window, which can include chat and player names.
- Your settings, including the bot token and webhook URL, are saved on your PC in `%APPDATA%\stat_watcher.json`. Don't share that file.
- There is no account, license or server of ours. The app only talks to Discord, and to GitHub to check for updates.

Made by Mor.y. DM `mor.y` on Discord for more information!  
GitHub: https://github.com/JustMory3/SPTS-Stat-watcher
