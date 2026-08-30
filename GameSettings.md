# Description
You can configure Zyntra's GameSettings to make Zyntra behave in your expectation. Things that aren't configurable outside Zyntra can be configured here. A GameSettings can be made with the **context menu** in Unity.

# Variable
`public string gameName` - The name of your game. This is used to prevent data errors when importing files from other games using Zyntra.

`public double noteSpeed` - If your game uses speed-based mechanics then this default variable will suit your needs.

`public bool comboBreakOnGood` - Whether you should cut combo when a "Good" judgement is being made.

`public bool useHealth` - Whether the game uses health system or not.

`public int defaultHealth` - Default health point. Setting this with `useHealth` off would do nothing.

`public int maxHealth` - Default max health point, health cannot be over this number. Settings this with `useHealth` off would do nothing.

`public int healthDamage` - The number subtracted each time you damage the player. Setting this with `useHealth` off would do nothing.

`public enum DeathTrigger`
* `Ignore` - Completely ignore the player's death. The ScoreResult would still mark this as failed.
* `Menu` - Shows an overlay menu on death.
* `Quit` - Sends you directly to the result scene.

`public DeathTrigger deathTrigger` - How the game would handle game death. (once HP drops to zero.)