# Configure Steam Emulators

## Supported Emulators
* Goldberg
* Rune
* Empress 
* OnlineFix
* Codex
* SSE
* Ali213

## Setup Guide

### 1. Enable Steam Achievements
First, you'll need to configure Steam achievements in SuccessStory:

1. Go to **Add-ons > Generic > SuccessStory**
2. Enable "Steam achievements"
3. Authenticate your Steam account
4. Add your Steam API key
5. Enable "Is Private" in account settings

![Steam Libraries settings](https://github.com/user-attachments/assets/87a5d3fc-2abf-4cfb-83b1-37a12d971cd6)

### 2. Enable Local Achievement Tracking
Enable local achievement tracking for emulator support:

1. In the same settings panel, enable "Enable Local"
2. By default, SuccessStory will scan the default directories for achievements
3. You can set custom paths if your achievements are stored elsewhere

[Image: Show Enable Local setting and custom paths section]

### 3. Refresh Your Games
After setting up, refresh your games to start tracking achievements:

1. In Playnite, select all games (Ctrl+A)
2. Right-click > SuccessStory > Refresh Data
3. Wait for the refresh to complete

### 4. Force Steam AppID (When Needed)
If a game shows no achievements (not even 0/X), you might need to set the AppID manually:

[Image: Show Hades II with no achievement count]

In this case:
1. Right-click the game
2. Select SuccessStory > Force Steam AppID
3. Enter the correct Steam AppID
4. Refresh the game data

[Image: Show achievements appearing after AppID is set]

## Troubleshooting

* If achievements don't appear after refresh, check if:
  * The game exists on Steam
  * Your achievement files are in the correct location
  * You need to use Force Steam AppID

* For custom achievement paths:
  * Ensure the folder contains valid achievement data
  * Check file permissions
  * Verify the emulator is supported