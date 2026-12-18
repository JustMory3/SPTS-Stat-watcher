# Stat Watcher

Stat Watcher watches your roblox window while you're training in Super Power Training Simulator and it dms you on discord when something needs your attention. It only looks at the screen. It does not click, type or play for you. **its purely a QOL tool that observes and reports back to you.**

## What you'll need
- Windows 10 or 11
- discord web hook or bot

## Setup
1. Download the ZIP and extract **all** of it. Don't run the app from inside the ZIP, and don't move `StatWatcher.exe` out of its folder.
2. Open `StatWatcher.exe`. If Windows says it protected your PC, click **More info > Run anyway** (only for a copy from the official download link).
5. Tick the stats you are training.
6. Set **Alert after (seconds)**. The default is 30 and the minimum is 5. **recommended 300 seconds**
7. Choose any optional features, then click **Start**.

Keep Roblox open and **not minimized**. Other windows can cover it.

To change stats or features, click **Stop** first.

## What you get
If a ticked stat's popup isn't seen for your chosen time, you get a DM. You also get one if Roblox closes, is minimized or can't be seen for that long.


## Optional features
| Feature | What it does | At first |
|---|---|---|
| Attach screenshots to alerts | Adds a picture of the Roblox window | On |
| Quest finished alerts | DMs you once when a quest completes | Off |
| Gains and quest time estimate | Adds your last gain and time left to messages. The estimate needs a few minutes of progress | Off |
| Disconnect alert | DMs you when the disconnect box appears | Off |
| Blacklisted player alert | DMs you when the game reports someone from your blacklist is in your server | Off |
| !status and !ss commands | Lets you check on the app from Discord | Off |
| Hourly check-in | Sends a status message every hour | Off |
| Startup message | Confirms that watching has started | Off |

Turn on only what you need. The text-reading features use more CPU and memory.

## Commands
| Where | Command | What it does |
|---|---|---|
| DM to the bot | `!status` | Current status |
| DM to the bot | `!ss` | Current status with a screenshot |

`!status` and `!ss` need that feature ticked and the app running. Wait about 60-120 seconds after Start before sending one. Replies can take about 15 seconds.


## Privacy
- Messages and screenshots go from your PC through the discord API's to Discord channel. Screenshots show only the Roblox window, which can include chat and player names.


dm `mor.y` on discord for more information!
