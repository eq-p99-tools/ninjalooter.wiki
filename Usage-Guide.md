# Raid DKP Management
## Summary
NinjaLooter is an application that can be used to record raid attendance and run DKP auctions.

During a raid, one volunteer at a time will:
* Run NinjaLooter
* Take attendance at hourly intervals via a special `/who` macro
* Manage DKP auctions by pasting messages into EQ
* Export the results and load them into the EQDKP+ website
## Install
**Windows users**:
1. Download the latest version of NinjaLooter and unzip the executable into any location on your computer (recommend putting it in a folder called “NinjaLooter”)
2. In NinjaLooter:
   - Select `File > Set Log Directory`. Find the “Logs” directory where you’ve installed EverQuest.
   - Select `Bidding > Alliance > [Guild_Name]`
   - Select `Bidding > Drop Channels > ooc` (or configure as needed)
   - Select `Bidding > Bid Channels > auc` (or configure as needed)
   - Deselect `Bidding > Restrict to Alliance` if it is checked (this feature causes more trouble than it adds in value).
   - On the “Attendance Logs” tab, in the “Active Auctions” section, select “auc” (or whatever you use as the primary bidding channel) from the empty dropdown on the right.

> The described configuration expects players to announce item drops in `/ooc` and for auctions to take place in `/auc`. Your guild may choose different channels as you see fit.

**OSX/Linux users** (advanced, please ask for help if unsure how to proceed):
1. Clone the GitHub repository.
2. Make a virtualenv, activate it, and run `pip install -e .`
3. Run `python ninjalooter.py`

**In EverQuest**:
1. Create a macro for taking attendance -- the macro must first send a message that includes “RAIDTICK” in any channel, then the `/who` command (typically with no parameters) that will show everyone of interest.
2. In the “Options > Keys” menu in EverQuest, set a hotkey for “Paste from Clipboard”.

You’re all set to manage DKP for raids!

## Managing Raid DKP
> A raid tick is typically a 1-hour batch of raid activity.

While only one player should be in charge of taking attendance and running auctions during a raid tick, the same player does not need to be in charge for the entire duration of the raid.

If you are not an administrator of an EQDKP+ website, raid ticks should be exported from NinjaLooter and shared with an administrator to upload at a later date.

### Attendance
1. Ensure NinjaLooter is running
2. At the start of every hour, press your “RAIDTICK” macro once. This will create an entry on the “Attendance Logs” tab with the “RT” (raid tick) toggle set. Note that all `/who` activity will show up in this tab, but only those marked as a raid tick will be exported.
3. Ask all raiders who are piloting a character that is not their own to send you a tell during the raid tick matching `/t [Your Name] creditt [Their Name]`. The two “t” characters are required and are not a typo. This will create a record that they were playing another character, ensuring that they get the attendance DKP instead of the owner of the piloted character.
4. Review that the attendance record was taken correctly by double-clicking it. You will see other players from outside the guild/alliance listed; ignore them, they will be removed when uploaded to the EQDKP+ website. Please remove any guildmembers that are AFK and not part of the raid (e.g.: socking another target in the zone).
5. To record additional notes (for example: extra DKP to be awarded for participation during this raid tick, or an auction result not tracked inside the app), record this by sending a gratss message to any channel:
    - `/say gratss [notes]`
    - The two “s” characters are required and are not a typo.

### Auctions
1. Ensure NinjaLooter is running
2. Inform all raiders to link raid drops in `/ooc` (or other configured Drops Channel), and to not link other items in that channel.
3. When an item is linked in the configured Drops Channel, it will appear in the list of “Pending Drops”. Select it and click “DKP Bid” to start the auction. Items can be hidden from this list with double-click or by pressing “Ignore”. If an item is accidentally ignored, it can be found under “Bidding > Show Ignored Items...”.
4. Once an auction is started, use your “Paste from Clipboard” hotkey in EverQuest to let the raiders know to begin bidding. Due to a limitation in EverQuest, the clipboard message cannot automatically include the item link in it. It is recommended that you add the item link at the end of the message before sending it since all bidders must include the item link for their bid to be registered.
5. Active auctions show a timer which is only used to inform about the risk of rotting items. When an auction is almost complete, you may press “Copy Bid” again to load an updated message into the clipboard indicating the current highest bid and the amount of time remaining.
6. Once an auction has elapsed, press “Complete” to move it to the “Historical Auctions” section and use your “Paste from Clipboard” hotkey in EverQuest to congratulate the winner so they may loot their shiny.
7. If additional DKP is spent for a transaction during the raid tick (such as an item that did not get auctioned properly, which may happen if the raid DKP manager is temporarily AFK), any active raider may record this transaction by saying:
    - `/say gratss [Player Name] [Item] [DKP]`
    - The two “s” characters are required and are not a typo.

### Export
1. When the raid is done (or when your shift is over), select “File > Export to EQDKP+”. It is important that you choose this one, and not the other export option. Both will create Excel files, but only the EQDKP+ export will be in the proper format for import.
2. Save the file with a reasonable name (our recommended pattern is `[Target] [YY-MM-DD] [Start Time]-[End Time]`) and share it with an EQDKP+ website administrator, or upload it yourself if you know how to do that (the RaidLog Import process is currently outside the scope of this document).

### Upload
[Video tutorial on how to upload NinjaLooter exports to EQ DKP Plus](https://www.youtube.com/watch?v=sriX0WNKsNQ)

### Demo Video
[Video tutorial of NinjaLooter](https://www.youtube.com/watch?v=avU5WHs1UFs)

### Additional Configuration
A number of additional options are available to configure in `ninjalooter.ini`. Some examples are:

`[default]`
* `drop_cooldown`: number of seconds to wait before re-detecting the same item name as a valid drop
* `min_bid_time`: number of seconds to start the bid timer
* `numbers`: a comma separated list of numbers to cycle through for random rolls
* `alliances`: a comma separated list of available alliances in the format `Alliance:Guild1,Guild2,etc`. Configure this if you need to add a new alliance for your guild.