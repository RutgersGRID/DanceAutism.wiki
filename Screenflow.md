# Screenflow

## 1. Title Screen

![Title Screen](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/1__Title-Screen.png)

The Welcome/Title Screen.
Assets:

- Banner
  - Banner Background (this background can be used reused)
  - Banner Text - currently "Welcome to the Brain Dance Game"
- Characters
  - image of each character
- Start Button
  - Button Background
  - Button Text - "Start"
  - Start Button takes you to first screen of the Setup.
- Additional Notes:
  - Once setup has been complete, the Start Button should not make you go through it again.

## 2. Setup 1

![Setup 1](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/2__Setup1.png)

Setup1 - Room Setup
Assets:

- Banner
  - Banner Background
  - Banner Text - currently "Clear your space 1/7"
- Instruction
  - Instructional Text - currently "Let's get you started! First of all, clear a good space in front of your computer."
- Example Image
  - There needs to be an image that demonstrates/explains the need to clear a space.
- Back Button
  - Button Text - "Back"
  - Button takes you back to the Welcome screen.
- Next Button
  - Button Text - "Next"
  - Button takes you to Setup2 screen.

## 3. Setup 2

![Setup 2](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/3__Setup2.png)

Setup2 - Webcam Setup 1
Assets:

- Banner
  - Banner Background
  - Banner Text - currently "Webcam height 2/7"
- Instruction
  - Instructional Text - currently "Set the webcam up to your eye level where you plan on paying sitting or standing"
- Example Image
  - There needs to be an image that demonstrates/explains the eye-level need - it should also clearly show that the player needs to be at least a few feet away from the screen.
- Back Button
  - Button Text - "Back"
  - Button takes you back to the Setup1 screen.
- Next Button
  - Button Text - "Next"
  - Button takes you to Setup3 screen.


## 4. Setup 3

![Setup 3](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/4__Setup3.png)

Setup3 - Webcam Setup 2
Assets:

- Banner
  - Banner Background
  - Banner Text - currently "Adjust webcam 3/7"
- Instruction
  - Instructional Text1 - currently "Your webcam should be facing straight ahead."
  - Instructional Text2 - currently "If you need, use the tilt mechanism to make adjustments."
- Example Image
  - There needs to be an image that demonstrates/explains the tilt functionality.
- Back Button
  - Button Text - "Back"
  - Button takes you back to the Setup2 screen.
- Next Button
  - Button Text - "Next"
  - Button takes you to Setup4 screen.

## 5. Setup 4

![Setup 4](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/5__Setup4.png)

Setup4 - Lighting
Assets:

- Banner
  - Banner Background
  - Banner Text - currently "Lighting 4/7"
- Instruction
  - Instructional Text1 - currently "Next, let's make sure your room is well lit overall."
  - Instructional Text2 - currently "If possible avoid direct sunlight getting between you and your screen"
- Example Image
  - There needs to be two images, one showing potential glare from direct sunlight and the other showing that light blocked.
- Back Button
  - Button Text - "Back"
  - Button takes you back to the Setup3 screen.
- Next Button
  - Button Text - "Next"
  - Button takes you to Setup5 screen.

## 6. Setup 5

![Setup 5](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/6__Setup5.png)

Setup5 - Review the Room?
Assets:

- Banner
  - Banner Background
  - Banner Text - currently "Lighting 5/7"
- Instruction
  - Instructional Text1 - currently "Almost done!"
  - Instructional Text2 - currently "Your screen should rougly look like this. You should be able to see your face and the floor."
- Example Image
  - An image showing what the room should look like.
- Camera View
  - The view from the camera.
- Camera View Fail Mode
  - There should be an additional text area that pops up and says "Camera Not Detected" or something like that if the camera isn't working.
- Back Button
  - Button Text - "Back"
  - Button takes you back to the Setup4 screen.
- Next Button
  - Button Text - "Next"
  - Button takes you to Setup6 screen.
- Additional Notes
  - I'm unsure what this screen is attempting to do.
  - I've assumed we are displaying the example on the left and the camera view on the right?
  - It also seems strange to have a note about seeing your face before the stand-in-view step of setup. I think this is meant to be a "you should be able to see a clear space on the screen" type suggestion.

## 7. Setup 6

![Setup 6](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/7__Setup6.png)

Setup6 - Camera Check 1
Assets:

- Banner
  - Banner Background
  - Banner Text - currently "Camera Check 6/7"
- Instruction
  - **Note:** This instruction is in a different place than all those before, so you'll need a separate object for it. However, it looks like it will be in the place as the in-game instructions, so you can probably re-use that (or re-use this for that!).
  - Instructional Text1 - currently "Sit or stand in front of the camera so you are in view"
- Example Image
  - **Note: There should not be an example image. Instead the camera view is shown.**
- Camera View
  - The view from the camera.
- Camera View Fail Mode
  - There should be an additional text area that pops up and says "Camera Not Detected" or something like that if the camera isn't working.
- Back Button
  - **Note: No buttons here -- the screen should automatically change when it detects a player.**
- Next Button
  - **Note: No buttons here -- the screen should automatically change when it detects a player.**
- Additional Notes
  - There probably should be a back button that goes back to Setup5.
  - If possible, it might be nice to have some sort of hint on where the player should be.

## 8. Setup 7

![Setup 7](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/8__Setup7.png)

Setup7 - Camera Check 2
Assets:

- Banner
  - Banner Background
  - Banner Text - currently "Camera Check 7/7"
- Instruction
  - **Note:** This instruction is also in the in-game instruction area.
  - Instructional Text1 - currently "Player detected! Perfect! Let's get started!"
- Example Image
  - **Note: There should not be an example image. Instead the camera view is shown.**
- Camera View
  - The view from the camera.
- Camera View Fail Mode
  - There should be an additional text area that pops up and says "Camera Not Detected" or something like that if the camera isn't working.
- Back Button
  - Button Text - "Back"
  - Button takes you back to the Setup6 screen.
- Next Button
  - Button Text - "Next"
  - Button takes you to the Main Menu screen.
- Additional Notes
  - There probably should be a back button that goes back to Setup5.
  - If possible, it might be nice to have some sort of hint on where the player should be.

## 9. Main Menu - Choose Dance

![Main Menu - Choose Dance](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/9__Main-Menu__Choose_Dance.png)

Main Menu - This scren shows all the Brain Dance options, and has buttons that return to the Welcome/Title screen, launch Settings, launch the Music Player, and launch the Your Progress screen.

Assets:

- Banner
  - Banner Background
  - Banner Text - currently "Choose a Brain Dance"
- Button Row
  - Title
    - This button takes you back to the Title Screen
  - Settings
    - This button takes you to Game Settings.
  - Music Player
    - This button takes you to the Music Player
  - Your Progress
    - This button takes you to the Lifetime Progress Page.
- Dance Option Grouping
  - This is either two rows or one row with auto-wrapping (Unity uses CSS Flex rules for layout)
  - Each Dance Option is an image of one of the characters, in a relevant pose, with the name of that option below it.
  - The options are:
    - Breathing
    - Tactile
    - Core Distal
    - Head Tail
    - Upper Lower
    - Body Side
    - Cross Lateral
    - Vestibular
  - Image assets for options:
    - Breathing
    - Tactile
    - Core Distal
    - Head Tail
    - Upper Lower
    - Body Side
    - Cross Lateral
    - Vestibular

- Additional Notes
  - This is the main "hub" for the game once setup is complete. It's the page that players will return to over and over.

## 10. Settings - Game Settings

![Settings - Game Settings](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/10__Settings__Game-Settings.png)



## 11. Settings - Sitting Mode

![Settings - Sitting Mode](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/11_Settings__Sitting_Mode.png)

## 12. Settings - Visual Settings

![Settings - Visual Settings](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/12__Settings__Visual-Settings.png)

## 13. Settings - Audio Settings

![Settings - Audio Settings](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/13__Settings__Audio-Settings.png)

## 14. Settings - Credits About

![Settings - Credits About](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/14__Settings_Credits-About.png)

## 15. Music Player

![Music Player](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/15__Music_Player.png)

## 16. Your Progress

![Your Progress](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/16__Your-Progress.png)

## 17. Dance Start - Description of Dance Benefits

![Dance Start - Description of Dance Benefits](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/17__Dance-Start__(description-of-dance-benefits).png)

## 18. Dance Demo 1 - Description of Movements

![Dance Demo 1 - Description of Movements](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/18__Dance-Demo1__(description-of-movements).png)

## 19. Dance Demo 2 - Specific Movements

![Dance Demo 2 - Specific Movements](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/19__Dance-Demo2__(specific-movements).png)

## 20. Dance Demo 3 - Are You Ready

![Dance Demo 3 - Are You Ready](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/20__Dance-Demo3__(are-you-ready).png)

## 21. Dance Start Countdown

![Dance Start Countdown](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/21__Dance-Start-Countdown.png)

## 22. Dance Screen Example 1 - With Movement Targets

![Dance Screen Example 1 - With Movement Targets](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/22__Dance-Screen-Example1__(with-movement-targets).png)

## 23. Dance Screen Example 2 - With Game Feedback

![Dance Screen Example 2 - With Game Feedback](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/23__Dance-Screen-Example2__(with-game-feedback).png)

## 24. Dance Screen Example 3 - Activity Complete

![Dance Screen Example 3 - Activity Complete](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/24__Dance-Screen-Example3__(activity-complete).png)

## 25. Dance Summary Screen 1 - Playback Recorded Arm Movement and Points Earned

![Dance Summary Screen 1 - Playback Recorded Arm Movement and Points Earned](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/25__Dance-Summary-Screen1__playback-recorded-arm-movement-and-points-earned.png)

## 25. Dance Summary Screen 2 - Time Recorded

![Dance Summary Screen 2 - Time Recorded](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/25__Dance-Summary-Screen2__time-recorded.png)

## 26. Dance Summary and Totals - This Dance Plus Lifetime Totals

![Dance Summary and Totals - This Dance Plus Lifetime Totals](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/26__Dance-Summary-and-Totals__(this-dance-plus-lifetime-totals).png)

## 27. Dance - Done or Retry

![Dance - Done or Retry](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/27__Dance__Done-or-Retry.png)
