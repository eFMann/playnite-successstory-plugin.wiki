# Configure Steam Emulators

## Supported Emulators
* Goldberg
* GSE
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
3. Go to **Add-ons > Generic > SuccessStory > Libraries**
4. Authenticate your Steam account
4. Add your Steam API key
5. Enable "Is Private" in account settings

![Steam Libraries settings](https://github.com/user-attachments/assets/89b20d15-fbbf-4ad8-a86f-67d6349c2de0)

### 2. Enable Local Achievement Tracking
Enable local achievement tracking for Steam Emulator support:

1. Go back to **Add-ons > Generic > SuccessStory** and tick "Enable Local"
2. By default, SuccessStory will scan the default directories for achievements
![Already added Paths](https://github.com/user-attachments/assets/880efe89-2f09-4df2-ba74-e3e781d79b46)
3. You can set custom paths if your achievements are stored elsewhere
![custom paths](https://github.com/user-attachments/assets/c8dfe970-b5f4-43a0-9c34-74f93e7f9ec5)


### 3. Refresh Your Games
After setting up, refresh your games to start tracking achievements:

1. In Playnite, select all games (Ctrl+A)
2. Right-click > SuccessStory > Refresh Data
3. Wait for the refresh to complete

### 4. Force Steam AppID (When Needed)
If a game shows no achievements (not even 0/X), you might need to set the AppID manually:

![lotf no ach](https://github.com/user-attachments/assets/35e3fc07-4a53-4c8b-ad1f-319a891bb2df)

In this case:
1. Right-click the game
2. Select SuccessStory > Force Steam AppID
3. Enter the correct Steam AppID
4. Refresh the game data

![lotf 3 ach](https://github.com/user-attachments/assets/e172ec26-5be6-468f-a831-c57cf84053e9)

## Troubleshooting

* If achievements don't appear after refresh, check if:
  * The game exists on Steam
  * Your achievement files are in the correct location
  * You need to use Force Steam AppID

* For custom achievement paths:
  * Ensure the folder contains valid achievement data
  * Check file permissions
  * Verify the emulator is supported