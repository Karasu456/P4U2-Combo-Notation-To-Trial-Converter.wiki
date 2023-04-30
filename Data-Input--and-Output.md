## Input
Our primary data input is going to be placed in the top right textbox in the app and our combo's inputs will be spliced through the usage of " > " delimiters. While, secondary user input will be through the trial settings placed on the left side of the application. These include character specific settings, like Teddie's set Item or Junpei's current Score, and general trial settings, like enemy behavior, counter hit settings, Shadow vs. Normal characters, and more.
| General Setting | Corresponding Setting Result |
| ------- | -------- |
| Select a Character | Chooses Character Dictionary to reference to compile the Combo Trial Data. |
| Stage Position | Positioning of the characters, includes far away, near corner, or at corner. |
| Enemy Behavior | Enemy behavior options, includes jumping, crouching, or attacking. |
| Counter | Counter hit setting. |
| HP(%) | Percent of HP the player has. Accepts values between 1-99. |
| SP(%) | Percent of SP the player has. If Awakening? is unchecked, accepts values between 1 - 99. If Awakening? is checked, accepts values between 1 - 149. |
| Burst Ready? | Setting to set the current Burst gauge to 100%. |
| SP Full? | Setting to set the percent of SP to the maximum amount, regardless of Awakening?'s check state. If an input in SP(%) exceeds, 99 or 149(Awakening? checked), this will be checked and added. |
| Awakening? | Sets the player in their Awakening state. If checked, the user will not be able to select Shadow and vice versa. |
| Instant Kill Ready? | Sets the player in a state ready to use their Instant Kill move. Shadow characters cannot use this. |
| Heal After Combo? | After the combo is finished, the player and enemy dummy will have their HP recovered. |
| Heal Enemy Only? | After the combo is finished, only the enemy will have their HP recovered. |
| Player Panic? | Sets the player in a panic status that reverses their Left/Right controls. |
| Player Shock? | Sets the player in a shock status that limits their mobility to only use a hop or advancing special moves. |
| Persona Broken? | Sets both the player and enemy in a state where their persona's are broken and unusable. |
| Enemy Fear? | Sets the enemy in a fear status that forces a fatal counter when they are counter hit, makes breaking grabs impossible, and powers Ghastly Wail supers. |
| No Miss? | A trial mode setting that doesn't drop progression in the trial when a move isn't timed correctly. Best to use for special move demonstration challenges with the setting of Use Every Move?. |
| Use Every Move? | A trial mode setting that requires the player to use every move listed in the combo trial but is still limited to the moves being within the same combo. If paired with No Miss?, you can create trials for showcasing every special/super move. |
| Shadow | If applicable, this will update the current dictionary used to create the Combo Trial Data to be for a character's Shadow form. Also enables Infinite Frenzy? and disables Awakening?/Instant Kill Ready? to be checked. |
| Infinite Frenzy? | Sets the player's Shadow Frenzy state to be infinite rather than the original timer. |

| Character Specific Setting | Corresponding Setting Result |
| ------- | -------- |
| (Yosuke) - Infinite Sukukaja? | Sets Yosuke's Sukukaja super to never run out. |
| (Chie) - Charge Level | Sets Chie's Power Charge level to be the selected value and they do not run out. |
| (Yukiko) - Initial Fire Level | Sets Yukiko's Initial Fire Level to the selected value. |
| (Yukiko) - Fire Break Fast Recovery? | Sets Yukiko's Fire Break recharge to have a rapid recovery. |
| (Teddie) - Initial Item 1 | Sets Teddie's first item to be the selected value. |
| (Teddie) - Initial Item 2 | Sets Teddie's second item to be the selected value. |
| (Teddie) - Fix Item 1? | Fixes Teddie's first item to be the selected value. |
| (Teddie) - Fix Item 2? | Fixes Teddie's second item to be the selected value. |
| (Teddie) - Mystery Teddie SP Fast Recovery? | Sets Teddie's Mystery Teddie SP recharge to have a rapid recovery. |
| (Naoto) - Fate Setting | Fixes Naoto's Fate counter to be the selected value. |
| (Akihiko) - Thunder Fists Always On? | Sets Akihiko's Thunder Fists status to always be active. |
| (Aigis) - Max Ammo | Sets Aigis' maximum ammo count to be the selected value. |
| (Aigis) - Orgia Fast Recovery? | Sets Aigis' Orgia Mode recharge to have a rapid recovery. |
| (Aigis) - Ammo Fast Recovery? | Sets Aigis' Ammo recharge to have a rapid recovery. |
| (Labrys) - Initial Axe Level | Sets Labrys' Initial Axe Level to be the selected value. |
| (S. Labrys) - Titanomachia Fast Recovery? | Sets S. Labrys' Titanomachia recharge to have a rapid recovery. |
| (Junpei) - Score | Sets Junpei's score count to be the selected value. |
| (Junpei) - Full Run Count? | Sets Junpei's score count to be 55. |
| (Junpei) - Never Activate Victory Cry? | Sets Junpei's victory cry status to never activate. Useful for non-clean hit routes. |
| (Rise) - Analyze Always On? | Sets Rise's Analyze status to always be active. |
| (Rise) - Tetrakarn Fast Recovery? | Sets Rise's Tetrakarn/Makarakarn recharge to have a rapid recovery. |
| (Rise) - Risette Field Fast Recovery? | Sets Rise's Risette Field recharge to have a rapid recovery. |
| (Adachi) - Heat Riser Always On? | Sets Adachi's Heat Riser status to always be active. |
| (Adachi) - Magatsu Mandala Always On? | Sets Adachi's Magatsu Mandala status to always be active. |
| (Marie) - Weather | Sets Marie's Weather status to be the selected value. |

## Output
Our data output is going to be in the form of two DataGridView objects on the right side of the app. The first one, in the middle of the app, is going to be dedicated to our current combo's settings and character specific settings. While the second one, in the bottom right corner, is dedicated to the combo's associated trial data. Both of the DataGridView's right columns, will be the cells that we'll need to copy & paste into [Kiwi515's P4U2 Trial Editor](https://github.com/kiwi515/P4U2TrialEditor) to create a new custom trial.

![P4U2 Combo Notation To Trial Converter Controls](https://user-images.githubusercontent.com/99434390/233851832-eb3dcffa-a333-4238-95b7-9a55996837f0.png)

![Copy-Pasted Data into Kiwi515's P4U2 Trial Editor](https://user-images.githubusercontent.com/99434390/233851831-c9588649-6fbc-40d7-8b4c-c896d381e119.png)