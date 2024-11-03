## Supported Emulators
* Rune
* Codex
* Goldberg
* GSE
* OnlineFix
* Empress
* SSE
* Ali213

Setup Guide
1. Enable Steam Achievements
First, you'll need to configure Steam achievements in SuccessStory:

Go to Add-ons > Generic > SuccessStory
Enable "Steam achievements"
Authenticate your Steam account
Add your Steam API key
Enable "Is Private" in account settings

[Image: Show settings panel with Steam achievements enabled]
2. Enable Local Achievement Tracking
Enable local achievement tracking for emulator support:

In the same settings panel, enable "Enable Local"
By default, SuccessStory will scan the default directories for achievements
You can set custom paths if your achievements are stored elsewhere

[Image: Show Enable Local setting and custom paths section]
3. Refresh Your Games
After setting up, refresh your games to start tracking achievements:

In Playnite, select all games (Ctrl+A)
Right-click > SuccessStory > Refresh Data
Wait for the refresh to complete

4. Force Steam AppID (When Needed)
If a game shows no achievements (not even 0/X), you might need to set the AppID manually:
[Image: Show Hades II with no achievement count]
In this case:

Right-click the game
Select SuccessStory > Force Steam AppID
Enter the correct Steam AppID
Refresh the game data

[Image: Show achievements appearing after AppID is set]
Troubleshooting

If achievements don't appear after refresh, check if:

The game exists on Steam
Your achievement files are in the correct location
You need to use Force Steam AppID


For custom achievement paths:

Ensure the folder contains valid achievement data
Check file permissions
Verify the emulator is supportedon
3. Add your achievement folder locations