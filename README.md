# Stat Watcher

Stat Watcher watches your roblox window while you're training in Super Power Training Simulator and it dms you on discord when something needs your attention. It only looks at the screen. It does not click, type or play for you.

## What you'll need
- Windows 10 or 11
- access role given by the owner
- Direct messages turned on for that server (right-click the server > Privacy Settings > Direct Messages)

## Setup
1. Download the ZIP and extract **all** of it. Don't run the app from inside the ZIP, and don't move `StatWatcher.exe` out of its folder.
2. Open `StatWatcher.exe`. If Windows says it protected your PC, click **More info > Run anyway** (only for a copy from the official download link).
3. In the Discord server, type `/key`. Only you can see the reply.
4. Paste the key into the app.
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

# let the macro run for 2-3 minutes before testing commands

Turn on only what you need. The text-reading features use more CPU and memory.

## Commands
| Where | Command | What it does |
|---|---|---|
| Server | `/key` | Gives you a new key. Your old one stops working |
| DM to the bot | `!status` | Current status |
| DM to the bot | `!ss` | Current status with a screenshot |

`!status` and `!ss` need that feature ticked and the app running. Wait about 15 seconds after Start before sending one. Replies can take about 15 seconds.

## Your key
- One key works on one PC. Don't share it.
- Changing PC? Run `/key` again and paste the new key.

## Privacy
- Messages and screenshots go from your PC through the app's server to your Discord DM. Screenshots show only the Roblox window, which can include chat and player names.
- The server stores your Discord ID, your key, a scrambled ID for your PC, app version, last seen time and counts of starts and alerts.
- Your key and settings are saved on your PC in `%APPDATA%\stat_watcher_licensed.json`. 

## Problems
| Message or problem | What to do |
|---|---|
| Invalid key | Run `/key` and paste the new one |
| Key is used on another PC | Run `/key` again |
| acess role removed / You are not in the server | Check your role in the server |
| Your access was revoked | Contact the owner |
| Can't connect to the license server | Check your internet. Some networks block it, so try a VPN |
| Send failed (Allow DMs from server members) | Turn on direct messages for the server |
| No picture from Roblox / Roblox is minimized | Restore the Roblox window |
| False "not seen" alerts | Raise the alert time, and check the right stats are ticked |
| Quest text not read | Make sure the quest panel is fully visible and not tiny |

dm `mor.y` on discord for more information!
