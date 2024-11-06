## Overview
First-time implementation of Xbox 360 achievements through Xenia Canary emulator.

## Setup
1. Go to Add-ons > Generic > SuccessStory and tick "Enable Xbox360 achievements"

![Untitled (600 x 230 px) (600 x 180 px)](https://github.com/user-attachments/assets/1da7ec1c-94f0-4f8c-95ae-4dff89b15176)

2. Specify your Xenia_canary.exe path in SuccessStory settings

![Untitled (600 x 230 px) (600 x 180 px) (1)](https://github.com/user-attachments/assets/fb4b1e21-d666-4b71-91e7-a1f7595da3cd)

3. For this method to work, first you must Add Manual achievements to your Xbox360 Game via ExoPhase. Right click > SuccessStory > Add > ExoPhase > {YourXbox360GameName}

![Make sure you select Xbox 360](https://github.com/user-attachments/assets/52b8c06b-c5be-42b0-9fba-3597e78d1e34)

4. Play the game, unlock a new achievement and Success Story will auto update this for you. 

![Make sure you select Xbox 360 (1)](https://github.com/user-attachments/assets/7d4d16cb-01f9-4ce2-9cc0-19387e3e324b)

Notification Pop Ups will be triggered by Xenia Canary Emulator.

![Make sure you select Xbox 360 (2)](https://github.com/user-attachments/assets/9728dfa5-8a38-4749-95e8-4b9c5ef09d25)

Note: Xenia Canary Emu compared to many other Emulators (DuckStation, PCX2, RPCS3, Dolphin) has a very basic achievements implementation. Xenia emu doesn't store this info properly, it only logs the achievements unlocked in your previous session. Meaning, the notification pop-ups will be triggered every time you play the game and unlock the same achievement. 




## Supported Features
* Real-time achievement tracking
* Achievement notifications via Xenia Canary Emu

### Special Thanks
A huge thank you to [Koriebonx98](https://github.com/Koriebonx98) for providing the foundational PowerShell scripts that made Xbox 360 achievement support possible. His early implementation was key in bringing this feature to life.