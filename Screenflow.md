# Screenflow

## General Notes

1. All text should have a background behind it for contrast. We can't know what the color scheme of any room might be, so we need to ensure accessibility by putting backgrounds behind any text.
2. For simplicity, we should decide on a font size/height and weight (bold, bolder, etc) for the summary banners and style the rest of the text based on those.
   1. Banner as Header1 (I don't think Unity uses html headers, just using this as a placeholder name). We can try something like 36pt, bold for the summaries.
   2. Button Text as Header2, 30pt, bold?
   3. Instructional Text during setup doesn't need to be as big or bold, so perhaps 24pt?
   4. Dance text - text meant to be seen on a screen that shows the player or character in the center of the screen - should also be large and clear. I'd use the same size as the banner, 36pt, but not use bold.
   5. Other text (like character backgrounds on the character select screen) can probably also be 24pt.
   6. All these numbers should be defaults -- there should be a control that lets you increase/decrease size in settings (probably with a max and min).
3. For additional simplicity, I suggest the creation of several commonly used 'zones'.
   1. Banner zone - Always 15% of the screen height, always moved about 3% from the top edge of the screen
   2. Low Button Row
      1. Used during setup screens and game settings.
      2. Always about 15% of the screen height (should be built around the font size we choose), and spaced evenly (flex: spaced-evenly)
   3. High Button Row
      1. Used for Main Menu screen and Settings screens
      2. Same size/height as the Low Button Row, but located just below the banner area.
4. Nearly all "bells and whistles" features should be enabled/disabled in settings.
   1. Perhaps the player wants to turn off distracting audio cues, or the animated stars, the character, or even the camera (for guidance mode with no visual feedback).
5. Some sort of controller is needed. There are menus and settings and such that need to be modified. Doing this all with gestures could be quite difficult, especially for anyone with mobility issues. We need to make sure there are basic controller functions.
6. There are several screens with no obvious way of moving forward.
   1. There should probably be an exit/back button on all screens, always in the same place, that can be used with any connected controller/mouse OR a gesture like pointing up.

## 1. Title Screen

![Title Screen](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/1__Title-Screen.png)

The Welcome/Title Screen.
Assets:

- Banner
  - Banner Background (this background can be used reused)
  - Banner Text - currently "Welcome to the Brain Dance Game"
- Characters
  - image of each character as a group
  - centered
  - taking up about 50% of the screen height
- Main Text area
  - "Welcome to the Brain Dance Game"
  - "Introduction Text. Concept"
- Start Button
  - Button Background
  - Button Text - "Start"
  - Start Button takes you to first screen of the Setup.
- Additional Notes:
  - Once setup has been complete, the Start Button should not make you go through it again.
  - I don't think we need both the Banner welcome AND the text welcome. I vote we remove the banner from this screen/scene.
  - I don't really know what "Introduction Text. Concept" is for -- I don't think it's needed. If we want an "About", then make it a separate menu item on the menu screen or put it under settings (which is where it is in the storyboard)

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
  - Instructional Text - currently "Set the webcam up to your eye level where you plan on playing, sitting or standing."
- Example Image
  - There needs to be an image that demonstrates/explains the eye-level need
  - storyboard image: https://rutgers.app.box.com/file/2053549965527
- Back Button
  - Button Text - "Back"
  - Button takes you back to the Setup1 screen.
- Next Button
  - Button Text - "Next"
  - Button takes you to Setup3 screen.
- Additional Notes:
  - The image should probably also clearly show that the player needs to be at least a few feet away from the screen.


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
  - storyboard image: https://rutgers.app.box.com/file/2053553574234
- Back Button
  - Button Text - "Back"
  - Button takes you back to the Setup2 screen.
- Next Button
  - Button Text - "Next"
  - Button takes you to Setup4 screen.

## 5. Setup 4

![Setup 4](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/5__Setup4.png)

Setup4 - Lighting

**This screen is a safety check, not a picture-quality one.** The constraint is two-sided, and the two
sides protect different things:

- **Too dark → the player can't see.** They are about to move around a space they cannot properly see,
  and they may not spot items they could trip over.
- **Too bright → the camera can't see.** Direct sunlight through a window washes out the feed and pose
  detection degrades.

The copy must give the *reason*, not just the instruction. "Make sure your room is well lit" tells a
player what to do but not what they are protecting themselves from, and players who need explicit
reasoning are badly served by that.

Assets:

- Banner
  - Banner Background
  - Banner Text - currently "Lighting 4/7"
- Instruction
  - Instructional Text1 - "Make sure you can see your whole space clearly."
  - Instructional Text2 - "If it's too dark you might not see something you could trip on."
  - Instructional Text3 - "If sunlight shines into the camera, it can't see you properly."
- Example Image
  - Three images, shown side by side at equal size: **too dark** (obstacles hard to make out),
    **glare** (direct sunlight into the camera), and **just right**.
  - The earlier version of this screen showed only two images — glare, and that light blocked — so the
    too-dark half of the constraint had no picture and no words. The dark case is the safety case and
    needs to be shown.
  - storyboard image (glare): https://rutgers.app.box.com/file/2053547822304
  - storyboard image (blocked): https://rutgers.app.box.com/file/2053549813507
  - storyboard image (too dark): TO BE MADE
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
    - Breathing - https://rutgers.app.box.com/file/2053556491160
    - Tactile - https://rutgers.app.box.com/file/2053550073122
    - Core Distal - https://rutgers.app.box.com/file/2053549155641
    - Head Tail - https://rutgers.app.box.com/file/2053557621487
    - Upper Lower - https://rutgers.app.box.com/file/2053556910479
    - Body Side - https://rutgers.app.box.com/file/2053557705367
    - Cross Lateral - https://rutgers.app.box.com/file/2053547548675
    - Vestibular - https://rutgers.app.box.com/file/2053546777366

- Additional Notes
  - This is the main "hub" for the game once setup is complete. It's the page that players will return to over and over.

## 10. Settings - Game Settings

![Settings - Game Settings](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/10__Settings__Game-Settings.png)

Settings - Game Settings
Assets:

- Banner
  - Banner Background
  - Banner Text - Settings - Game & Partner Settings"
- Settings Button Row
  - **These buttons do not match the previous used buttons (they're more rounded)**
  - Game Settings - should probably be grayed out since we're already here.
  - Visual Settings - launches Visual Settings page.
  - Audio Settings - launches Audio Settings page.
  - Credits/About - launches Credits/About page.
  - Save and Back - returns to Main Menu.
- Partner Select
  - Partner Description Box
    - Partner Image - David - https://rutgers.app.box.com/file/2053550478930
    - Partner Name - "David"
    - Partner Description - "David's passions include music and technology. You'll often find him with his headphones on, enjoying his favorite tunes which help him focus and relax. He's also fascinated by all things mechanical and digital, constatly tinkering with dagets and delving into the intricacies of computer systems."
    - Age - "17"
    - Fun Fact 1: "Favorite Food Kimchi Jegae"
    - Fun Fact 2: "Tinkering Level: *****"
  - Other Parner A
    - Parner Image
  - Other Parner B
    - Parner Image
- Game Option Buttons
  - Game Speed Button
    - Slow
    - Medium
    - Fast
  - Game Mode Button
    - Standing
      - When changing from one mode to another, the other image should be loaded.
      - Dave Standing: https://rutgers.app.box.com/file/2053550478930
    - Sitting
      - When changing from one mode to another, the other image should be loaded.
      - Dave Sitting: https://rutgers.app.box.com/file/2053559680020
- Additional Notes
  - Why "Partner" and not "Character"?
  - We need the name, description, age, and "fun facts" about each character.
  - I'd avoid "slow" and instead use something like "Relaxed", and for faster speeds, "Moderate" and "Fast" or "Take it Easy", "Now We're Moving" and "Workout Mode"
  - "Save and Back" button is potentially confusing.
    - If I switch from visual to audio settngs, do I lose changes I made on the visual page?
    - If I want to make sure to save my changes to video, I click save and back, then have to click settings on the main menu again, then click audio to make changes to that setting.
    - Either we should auto-save changes or we should have separate save and exit buttons.

## 11. Settings - Sitting Mode

![Settings - Sitting Mode](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/11_Settings__Sitting_Mode.png)

Same as 10. Settings - Game Settings, but with the character sitting.

## 12. Settings - Visual Settings

![Settings - Visual Settings](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/12__Settings__Visual-Settings.png)

Visual Settings
- Banner
  - Banner Background
  - Banner Text - "Settings/About - Visual Adjustments"
- Button Row
  - **These buttons do not match the previous used buttons (they're more rounded)**
  - Game Settings - launches Game Settings page.
  - Visual Settings - should probably be grayed out since we're already here.
  - Audio Settings - launches Audio Settings page.
  - Credits/About - launches Credits/About page.
  - Save and Back - returns to Main Menu.
- Example Display
  - A small visual display of what the screen will look like as you select various options here. This will need to be a simulated screenshot from in-game.
- Option Row - Contrast Levels
  - Option Row Text - "Contrast Levels: Multiple options for visual clarity"
  - Contrast Levels Button Row
    - **These buttons do not match any previous buttons.**
    - **The current setting should be highlighted in a different color to make it clear it is enabled.**
    - Low
    - Medium
    - High
- Option Row - Color Schemes
  - Option Row Text - "Color Schemes: Alternative pallettes for color sensitivity"
  - Color Schemes Button Row
    - **These buttons do not match any previous buttons.**
    - **The current setting should be highlighted in a different color to make it clear it is enabled.**
    - Default
    - Protanopia
    - Deuteranopia
    - Tritanopia
- Option Row - Animation Intensity
  - Option Row Text - "Animation Intensity: Adjustable for users with visual processing sensitivities"
  - Animation Intensity Button Row
    - **These buttons do not match any previous buttons.**
    - **The current setting should be highlighted in a different color to make it clear it is enabled.**
    - Default
    - Low
- Option Row - Text Size
  - Option Row Text - "Text Size: Scalable text options for readability"
  - Text Size Button Row
    - **These buttons do not match any previous buttons.**
    - **The current setting should be highlighted in a different color to make it clear it is enabled.**
    - Default
    - Large
- Option Row - Visual Complexity
  - Option Row Text - "Visual Complexity: Scalable text options for readability"
  - Visual Complexity Button Row
    - **These buttons were missing from the storyboard**
- Additional Notes:
    - Contrast Levels
    - What's being affected by this? There are no design notes.
    - Is this for the UI, for the character, for effects, for all of it?
    - If just UI, we can say "Interface Contrast: Adjust visibility of menus and text"
    - If for everything, "Display Contrast: Adjust on-screen element visibility"
    - Would lower contrast ever help visibility?
    - *Recommend*: "Visual Contrast
    - *Recommend*: Default, Enhanced, and Maximum for options/
  - Color Schemes: Alternative pallettes for color sensitivity
    - *Recommend* "Color Vision Modes" instead of "Color Schemes"
  - Animation Intensity: Adjustable for users with visual processing sensitivities
    - "Animation Intensity" is very unclear -- is this screen motion?
    - If this is motion on the screen, we should name this option something more clear
      - Motion Settings"
      - Screen Movement: Reduce animations and camera effects
      - Options should be "Default" and "Reduced"
    - Why are there only two options here? We could have Low and None.
  - Text Scale:
    - Why only 2 options?
    - If Contrast is also about text and menus, it should be grouped with Text Size
  - Visual Complexity: Simlified visual mode to reduce potential overwhelm
    - The entire row of options for this setting is missing.
    - Is this the amount of things on the screen? I assume so because of the word "overwhelm" but it's not clear.
    - "potential overwhelm" is a very odd phrase - it seems weirdly clinical but also uncertain
    - Is this controlling visual clutter, simplifying UI elements, removing background animations, removing any screen effects, all of the above?

## 13. Settings - Audio Settings

![Settings - Audio Settings](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/13__Settings__Audio-Settings.png)

Audio Settings
- Banner
  - Banner Background
  - Banner Text - "Settings/About - Audio Adjustments"
- Button Row
  - **These buttons do not match the previous used buttons (they're more rounded)**
  - Game Settings - launches Game Settings page.
  - Visual Settings - launches Video Settings page.
  - Audio Settings - should probably be grayed out since we're already here.
  - Credits/About - launches Credits/About page.
  - Save and Back - returns to Main Menu.
- Volume Levels TextBox
  - Title: "Volume Levels:"
  - Option Row: "Music" with a slider from off to max
  - Option Row: "Effects" with a slider from off to max
  - Option Row: "Narration" with a slider from off to max
    - I think "Voice" is better.
  - Additional Notes:
    - While the audio settings are pretty standard in games these days, the difference between the video settings and audio settings is so dramatic it's almost jarring.
    - **Shouldn't there be audio equivalents of "Animation Intensity" and "Visual Complexity"?**

## 14. Settings - Credits About

![Settings - Credits About](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/14__Settings_Credits-About.png)

Credits/About
- Banner
  - Banner Background
  - Banner Text - "Settings - Credits"
- Button Row
  - **These buttons do not match the previous used buttons (they're more rounded)**
  - Game Settings - launches Game Settings page.
  - Visual Settings - launches Video Settings page.
  - Audio Settings - launches Audio Settings page.
  - Credits/About - should probably be grayed out since we're already here.
  - Save and Back - returns to Main Menu.
- Text Box
  - Text is as follows:
  Brain Dance by Anne Green Gilbert
  Natalie Schultz-Kahwaty (Mason Gross Dance)
  Aaron Vaders-Collins
  Richard Anderson (University Online Educational Services - UOES)
  Michael Gradin (Assistant Director, University Online Educational Services - UOES)
  Kenny Chen (University Online Educational Services - UOES) - Project Manager and Game Designer
  Jackelinne Firme (University Online Educational Services - UOES)
  Rangoli Mittal
  Eric Yang
  Grants:
  GKV Foundation
  NJ Health Foundation
  Karma Foundation
  Rutgers Innovation Awards
- Additional Notes
  - This is all over the place. Aaron has no work place listed, Rick has no title, Maka has a title in (), Kenny has a title after the (), Jackie has no title, etc.
  - It has people who shouldn't be listed (Rangoli & Eric) and doesn't have any of the people who helped Natalie get the grant (like Jeff)
  - We should check with Natalie on who else should be credited.
  - We should check with each on how to credit them and their department.
  - We should be consistent in how they're displayed, though we can separate by units if we'd like.
  - Let's pick a format and be consistent.
  - I'd rather we were verbose and clear here than be concise, so we can fluff this up a bit and allow scrolling on the credits page. IE:
    - Inspired by Anne Green Gilbert's "Brain Dance". 
    - Special thanks to Dr. Gilbert for very graciously allowing us to use her work for this project!
    - Developed by Rutgers staff at Mason Gross School of the Arts and University Online Educational Services.
    - etc ...

## 15. Music Player

![Music Player](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/15__Music_Player.png)

Music Player
- Banner
  - Banner Background
  - Banner Text - "Music Player"
- There's no exit/escape button.
- The UI is a pretty simple audio player with the following elements:
  - "Cover Art" at the top, which appears to be the image used for the dance move
  - "Song" Title
  - "Artist"
  - Percentage played play-bar
  - time played / length of song
  - List of "songs"
- Additional Notes:
  - It's missing some features/functions
    - Pause, Stop, Start, Rewind
    - What happens if there are too many songs to display at once?
  - The "art" for the screen is the placeholder image for the camera scanning the room. I don't think we want the camera on the whole time, so we need something else to go here.
    - Recommend that we playback the character doing the specific move, on a loop, while the song is playing.
    - If we're getting 'fancy' let them choose which character dances (or just randomly select from the available models)
  
## 16. Your Progress

![Your Progress](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/16__Your-Progress.png)

Your Progress
- Banner
  - Banner Background
  - Banner Text - "Your Progress"
- There's no exit/escape button.
  - Character
    - Maybe the most often selected character.
  - Stats
    - Stats "header" - "Lifetime"
    - Stats Text:
      - "Time Spent" - the total time spent in active sessions.
      - "Total Points" - total points earned from active sessions.
      - "Level" - "Level 5 Super Hero"
- Additional Notes
  - There is a lot implied by this screen.
    - We'll need to track "real time" spent in activities.
    - We'll need to track points earned through activities.
      - We'll need to figure out a point scale.
        - 10 points per 'action' ?
        - Double points for each higher level of difficulty (10/20/40 points per action at the three levels of difficulty)?
      - We'll need to figure out titles for each level (or remove the titles, or remove level completely)
    - We'll need multiple accounts tracked in the game, so that if siblings play, each has individual stats.
    - How do we decide which character to show here? Last played, most often played, something else?
  - There needs to be a "back", "exit", or "Main Menu" button.

## 17. Dance Start - Description of Dance Benefits

![Dance Start - Description of Dance Benefits](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/17__Dance-Start__(description-of-dance-benefits).png)

Dance Start
- Banner
  - **No banner**
- Dance Description Box
  - Dance Box background color ()
  - Dance Move Name - "Cross Lateral"
  - Selected Character shown on left 40%
  - Dance Description shown on right 60%
- Dance Description Button Row
  - Centered top/bottom about 20% up from the bottom screen edge.
  - "Back" button - takes us back to the Main Menu/Choose Dance screen.
  - "Demo" button - takes us to Dance-Demo1 screen.
  - "Start" button - takes us to Dance-Start-Countdown
- Additional Notes:
  - The UI for the buttons is inconsistent across this storyboard, but we should make a choice and use it everywhere.

## 18. Dance Demo 1 - Description of Movements

![Dance Demo 1 - Description of Movements](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/18__Dance-Demo1__(description-of-movements).png)

Dance Demo 1
- Screen background - the screenshot here shows the "example" room, but earlier that was declared a placeholder
  - We can have a simple plain background
  - We should not show camera view, as it will have you, the player, in the background behind the character, and that could be confusing
  - We could ask Jackie to create a "dance hall" background
- Dance Title - "Cross Lateral" in the upper left corner.
- The character in the center of the screen.
- Dance Text
  - The text is centered and starts about 1/3rd up from the bottom of the screen.
  - "Welcome to Cross Lateral!"
  - "We'll be doing Cross-body movements like touching opposite knee to elbow."
- Additional Comments
  - Unclear how we proceed from here
    - Does it automatically move forward?
    - Do we assume the player has a controller? Do they press a button to continue?
    - Game could watch for a motion (thumbs up) but some people may not be able to do that motion.

## 19. Dance Demo 2 - Specific Movements

![Dance Demo 2 - Specific Movements](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/19__Dance-Demo2__(specific-movements).png)

Dance Demo 2

- Same title/background as Dance Demo 1
- Dance Text
  - The text is centered and starts about 1/3rd up from the bottom of the screen.
  - We'll need to put the movement into texts - this will be based on Natalie's examples.
    - "First watch me. Do this with your *body part*. Catch the stars."
- The character in the center of the screen.
- Animation
  - The character will need to perform the move(s) needed for this activity.
    - There are icons (stars) and movement path graphics (a path that shows how the specific body part moves).
- Additional Notes:
  - I don't believe we have anything for these "paths" yet.
  - This might be something we can pull from the motion data and draw based on that data?
    - For example, if the animation for the move starts with hands together, and the data knows where the hands are, and knows where the hands need to be at the end of this subset of motions for this activity, the game could generate an image from point 1 (start position) to point 2 (end position) for each motion that's part of the full activity.
    - Alternatively, we can design some very basic shapes 
      - basically a column with a narrower start point and thicker end point
        - This could be rotated as needed to direct from start to end.
        - This could also be the path for the icons/stars
          - which could also be animated to grow as they move through the path.
  - Do we also need some sort of animation to specifically imply the movement. Like a pulse or arrow or something that shows "hand goes this way"?
  - No clear way to advance here either. Does it autoadvance?
  - Is it just one movement example for each movement type?

## 20. Dance Demo 3 - Are You Ready
![Dance Demo 3 - Are You Ready](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/20__Dance-Demo3__(are-you-ready).png)

Dance Demo 3

- Same title/background as Dance Demo 1
- Dance Text
  - "Are you ready to give it a try?"
  - "Let's do it together."
- The character in the center of the screen.
- Additional Notes
  - Again, no way to advance
    - "Are you ready?" implies that it should wait until you're ready.
    - If we are auto advancing, the text should be changed to something like
      - "I think we're ready to go."
      - "Get ready!"

## 21. Dance Start Countdown
![Dance Start Countdown](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/21__Dance-Start-Countdown.png)

Dance Start Countdown

- Dance Title
  - The name of the activity is still in the left corner, same as Dance Demo 1
- Dance Text
  - The text is now centered on the screen (both top to bottom and left to right)
  - "3...2...1... Begin"
- Character
  - The character has moved to the left, centered around the 25% from the left side of the screen.
  - The character will be animated with the moves from the dance.
- Camera Display
  - The camera view is shown on the game, behind the character.
  - The player is seen at the center of the screen.
- Additional Notes / Questions
  - Does the countdown show up as "3 ..." then "2 ..." etc, or all together like on the image?

## 22. Dance Screen Example 1 - With Movement Targets

![Dance Screen Example 1 - With Movement Targets](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/22__Dance-Screen-Example1__(with-movement-targets).png)

Dance Screen Example - this is the actual gameplay (labeled example because it was an example in the storyboard)

- Dance Title
  - Still in the upper left corner
- Dance Text
  - The text is centered and starts about 1/3rd up from the bottom of the screen.
  - We'll need to put the movement into texts - this will be based on Natalie's examples.
    - "First watch me. Do this with your *body part*. Catch the stars."
- Character Animations
  - Character is still on the left, animated to do the activity.
- Dance Guides and animations
  - The 'motion tracks' need to be added.
  - stars need to be added
  - any 'move this way' animations (pulse/arrows) need to be added.
- Dance Instruction Audio
  - Are we using voice? It needs to play here, at the right timing for the movements.
    - "Lift your arms and reach out side to side" or whichever for when someone is doing a T-pose.
- Additional Notes / Questions:
  - Is there a break down of the individual moves and a description for each? A set of wav or mp3 files Rick can play as needed?
  - Is the character doing moves the player should be mirroring (which is what Natalie was doing) or is the character doing the next move. I think there were notes that implied the second, but I think we should do the first.

## 23. Dance Screen Example 2 - With Game Feedback

![Dance Screen Example 2 - With Game Feedback](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/23__Dance-Screen-Example2__(with-game-feedback).png)

Dance Screen Example 2

- This is largely the same as Dance Screen Example 2, except:
- Feedback Text
  - Text that acknowledges and encourages players appears here.
  - The text is currently at the same space as the Dance Text, which means it will either displacing instruction or the game will be going back and forth from instruction and praise.
  - The text should be moved -- either all the way to the bottom or all the way to the top. I suggest bottom.
  - The feedback text should be in a different color from the instructional text, to differentiate them. I think the feedback text should consistently be the same color all the time, however. (in some dance games, bad moves get a red "bad" feedback and good results are in green and blue -- we should have the same color for feedback the whole time, a different color from the instructions).
- Feedback Audio
  - Unclear from storyboard, but is there also a bit of audio feedback here?  "Great job!"  "Good"  "Keep going!"

## 24. Dance Screen Example 3 - Activity Complete

![Dance Screen Example 3 - Activity Complete](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/24__Dance-Screen-Example3__(activity-complete).png)

Dance Screen Example 3

- This screen has much of the same elemtns of Dance Demo 1
- Screen background - the screenshot here shows the "example" room, but earlier that was declared a placeholder
  - We can have a simple plain background
  - We should not show camera view, as it will have you, the player, in the background behind the character, and that could be confusing
  - We could ask Jackie to create a "dance hall" background
- Dance Title - 
  - The dance title is replaced with "Complete!" in the upper left corner.
  - I suggest it be "*Name of move* Complete!", so "Cross Lateral Complete!" in this case.
- The character in the center of the screen.
- Dance Text
  - The text is centered and starts about 1/3rd up from the bottom of the screen.
  - "Well done! Keep at it everyday to improve youself."
- Additional Comments
  - Unclear how we proceed from here
    - Does it automatically move forward?
  - The light/medium green text on top of the blue-green pants on the character is a decent example of the need for better contrast.
  - I don't think we should prescribe doing the exercise "everyday" because for some people that may not be possible. Just "Keep at it!" or "Keep at it to improve yourself!"

## 25. Dance Summary Screen 1 - Playback Recorded Arm Movement and Points Earned

![Dance Summary Screen 1 - Playback Recorded Arm Movement and Points Earned](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/25__Dance-Summary-Screen1__playback-recorded-arm-movement-and-points-earned.png)

Dance Summary Screen 1

- Summary banner at the top, same place as earlier banners.
  - "Summary"
  - I think this should include the exercise name, "Cross Lateral Summary"
- Movement pattern box
  - Large box with a white background.
  - Upper 3/4s of the screen
    - Some sort of indication of the movements made by the player during the exercise.
    - Unclear if it's just the hands? It doesn't seem to have anything low enough to be feet.
  - Some Stars
    - I don't know what these are or what they're for.
    - They also a different star than was used elsewhere.
  - Bottom 1/4 of the screen
    - Points earned during this exercise
    - "*###* Points"
- Additional Comments
  - Unclear how we proceed

## 25. Dance Summary Screen 2 - Time Recorded

![Dance Summary Screen 2 - Time Recorded](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/25__Dance-Summary-Screen2__time-recorded.png)


- Summary banner at the top, same place as earlier banners.
  - "Summary"
  - I think this should include the exercise name, "Cross Lateral Summary"
- Additional Time Added Text
  - "+ # Mins" with the # of minutes moved during the exercise
  - This is about 40% down from the top.
- Additional Time Added Image
  - taking up about the bottom 50% of the screen.
  - centered around the mid point of top/bottom and left/right of bottom 50%
  - This uses a clock image
  - Clock Image used in storybaord: https://rutgers.app.box.com/file/2053549619743
- Addition Notes
  - I'm not sure this page is useful in any meaningful way.
  - I'd suggest we skip it and just move directly to the screen 26.

## 26. Dance Summary and Totals - This Dance Plus Lifetime Totals

![Dance Summary and Totals - This Dance Plus Lifetime Totals](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/26__Dance-Summary-and-Totals__(this-dance-plus-lifetime-totals).png)

- Banner
  - "Your Progress"
- Character
  - The chosen character is centered in the left third of the screen and should take up about 80% of the height of the space.
- Scoring Text Area
  - Unlike most chunks of text, this one does not have a text box and background -- it should to match stylistically, and to give a background that ensures the text it legible/accessible.
  - Top area:
    - Starts about 25% down from the top of the screen.
    - "This Session" should be a banner header and should be something like "Progress This Session"
    - "Points: ###" - I suggest "### Points added"
    - "Time: #mins" - I don't see a need to abbrieviate minutes. I also suggest "# minutes" instead.
  - Bottom area:
    - Starts about 60% down frmo the top of the screen.
    - "Lifetime"
      - "Time Spent: total amount of playtime"
      - "Total Points: total # of points"
      - "Level 5 Super Hero"
- Additional Comments:
  - Lifetime stats mean we need to track each player individually. For purposes of getting the tech demo out, I believe this is a "nice to have" and not a "must have" feature.
  - "Level 5 Super Hero" also requires some sort of leveling system with titles and points needed to level - again, drop it for the demo, but if we're keeping it, we need to set up a leveling system.
    - "Level 1: Beginner"
    - "Level 2: "Shaking Loose"
    - etc ...
  - I suggest deformalizing the screen a little.
    - "### Points Earned" instead of "Points: ###" 
    - "+# Minutes Added" instead of "Time: #mins"
  - I also don't like "session" because it's unclear if it's just this last exercise we did or everything we did while playing for the last 30 minutes.
    - I suggest "You Just Earned", which combined with the changes to points/time makes it
    You Just Earned
      336 Points
      4 Minutes
  - I'd also deformalize the Lifetime numbers.
    - "### Points"
    - "### Time Spent Playing"
    - Title in quotes on the screen "Super Hero (level 5)"
  - No clear way to proceed.

## 27. Dance - Done or Retry

![Dance - Done or Retry](https://raw.githubusercontent.com/RutgersGRID/DanceAutism/main/Screenflow_Images/27__Dance__Done-or-Retry.png)

Done or Retry screen

- Camera view
  - The camera view is on.
- Buttons
  - There's a button row centered from top to bottom of the screen.
  - Buttons are nearly 3 times larger than usual.
  - They're space evenly (about the same space between them as between the left edge and first button and right edge and second/last button)
- Additional Comments
  - For some reason, this screen has an entirely different style of buttons. It shouldn't.
    - Make the buttons the default size.
    - Move them to the bottom, perhaps 20% up from the edge.
  - I'm not sure why we have the camera on here.
  