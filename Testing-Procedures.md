A comprehensive testing plan is included as:
```/Falling_Up_Test_Plan.pdf```

An editable version of the [Testing Document](https://docs.google.com/document/d/1JRRk8aNslYpcutnF0-EPZ1ZKUrV0vxHIQb4KtBZh7zw/edit) is available online via Google Docs.

This document lays out a testing strategy for _Falling Up_. It is a living document, and should be modified as new features are added. **The following test categories must be evaluated:**

## COMPATIBILITY TESTING
1. Ensure that game can runs on Android, Mac, and Windows (includes VR platforms). Ensure that the game can be progressed through on all targeted platforms (levels load as intended, etc.).
## CONFORMANCE TESTING
1. Ensure that game logic progresses as intended by the original development team. Game must be “beatable”.
2. Ensure that audio and video assets are presented as intended by the original development team. Audio and video must play simultaneously, and should not be cut off without user input.
3. Ensure that the player can progress through the game using a VR headset without experiencing motion sickness. Some degree of motion sickness is inevitable, but it can be largely alleviated through certain control/gameplay tricks.
## FUNCTIONAL TESTING
1. Test for proper collision detection on all interactable objects and doors. It should not be possible for the player to leave the indoor Meadowlark Hills area.
2. Test that doors open, close, and display proper animations.
3. The elevator doors must open when the the palyer is near, and the player must be transported to another level upon entering the elevator.
** All doors with clear windows should open after the action button is pressed. Pressing the action button near an open door should close it. Doors without clear windows should not open.
** The door to the apartment bedroom (level 2) should not open until the pills in the apartment bathroom are consumed.
4. Ensure that scripting logic drives the player to progress in the intended order. 
5. Ensure that textures are baked on the correct meshes, and that none are missing. Missing textures usually manifest themselves as dark grey meshes.
6. Ensure that all interactable objects provide interaction prompts as intended.
* (level 1) The puzzle should play video and audio (TreePuzzle -- TreePuzzle).
* (level 1) The Accounts Payable Sign should play audio (Key_Forgot_To_Pay_Wav)..
* (level 1) The Deck of Card should play video (Cards).
* (level 1) The Book should play video (Library).
* (level 1) The Horse Painting should play video and audio (Horsepainting -- HorsePainting).
* (level 1) The Pool Table should play video (Cueball).
* (level 2) The Carousel should play video and audio (Carousel -- Loren_She_Loved_Those_Wav).
* (level 2) The helmet should play audio (Loren_Truth_2500).
* (level 2) The Tractor Photo should play audio and video (TractorPhoto).
* (level 2) The Golden Gate Bridge picture should play audio (Bill_Golden_Gate_Wav).
* (level 2) The Shower should play audio (Loren_Sink_1000).
* (level 2) The Pill Bottle should play audio (Kay_I_m_Sorry_Wave).
* (level 2) The Coffee Table Hat should play audio (Loren_Della_s_Cancer_Wav).
* (level 2) The Cardboard Box should play audio (Kay_Time_To_Move_Wav).
* (level 2) The stereo should play audio and video upon insertion of the CD -- this is the final memory (FinalAudio -- FinalVideo). 

1. 1. 1. PERFORMANCE TESTING
1. 1. 1. Given current graphical flourishes, we’re targeting 60FPS on all platforms. Framerate should not dip below 30 on non-VR systems, and should not dip below 60 on VR systems. 
1. 1. 1. REGRESSION TESTING
1. 1. 1. Ensure that each new build of “Falling Up” undergoes the same testing plan -- no existing features should be broken when releasing a new build.
1. 1. 1. STRESS TESTING
1. 1. 1. Run game for a long period of time (30-60 minutes) to check for performance degradation (potentially due memory leaks).
1. 1. 1. Interact with many objects in quick succession. Ensure that transitions between interactions are seamless. Memories from different objects should not overlap their video or audio.
1. 1. 1. Check for performance consistency when rapidly switching between game states (pausing and unpausing, toggling the inventory list, etc.
1. 1. 1. SYSTEM TESTING
1. 1. 1. Ensure that all keyboard and mouse input (desktop)/gyroscope and touch screen input (mobile) works properly for the target system. 
1. 1. 1. Ensure that game can transition from windowed to full-screen mode (desktop).