# Creating the new Navi
To make a new navi to select, extend the `Player` class. 

```
// Starman.h

class Starman : public Player{
...
};
```

Set custom properties here such as name, HP, can it float over tiles, etc.

```
// Starman.cpp

Starman::Starman() : Player(), AI<Starman>(this), animationComponent(this), healthUI(this) {
   this->name = "Starman";
   this->hp = 300;
   this->isFloatShoe(true);
   this->setTexture(LOAD_TEXTURE(STARMAN_TEXTURE_ATLAS)); // IMPORTANT! This changes the navi graphic to yours!
}
```

# Mapping the Animations

Export the new `.animation` file for your navi using the BoomSheets Atlas tool made for the project.

The Player states expects animations with the following key state names:

* PLAYER_HIT
* PLAYER_IDLE
* PLAYER_MOVE
* PLAYER_SHOOT
* PLAYER_CANNON
* PLAYER_HEAL
* PLAYER_SWORD
* PLAYER_OW_RD

# Overworld

The engine plays the `PLAYER_OW_RD` animation for the overworld menu.

# Applying the Animations

The engine will automatically apply the animations. For custom battle behavior, see the later section, ["Extending the player behavior"](#extending-the-player-behavior).

# Adding the Navi to the Selection Menu

To add the navi to the navi select menu, we need to register the navi with the engine. Open up [bnQueueNaviRegistration.h](https://github.com/TheMaverickProgrammer/battlenetwork/blob/master/BattleNetwork/bnQueueNaviRegistration.h) and add the navi by creating a reference to a new `NaviInfo` object.

```
#pragma once

// Register these navis
#include "bnPlayer.h"
#include "bnStarman.h"
// #include "bnYourCustomNaviHere.h"

/***********************************************************************
************    Register your custom navis here    *********************
************************************************************************/

void QueueNaviRegistration() {
  /*********************************************************************
  **********            Register megaman            ********************
  **********************************************************************/
  auto megamanInfo = NAVIS.AddSpot();  // Register and create a NaviInfo roster object
  megamanInfo->SetNaviClass<Player>(); // Deffer loading of class type
  megamanInfo->SetSpecialDescription("Star of the series. Well rounded stats."); // Set property

  // Register the new Starman
  auto starmanInfo = NAVIS.AddSpot();
  starmanInfo->SetNaviClass<Starman>();
  starmanInfo->SetSpecialDescription("Projectile chips turn into arrows w/ rapid fire");
}
```

This registration also tells the engine to expect the overworld sprites in the same texture atlas you made for your navi. It does the same for the `.animation` file. Everything is all in one place this way.

# How It Works

The function `QueueNaviRegistration()` is a function that hooks into the load phase of the game as soon as the window starts. It tells the engine to expect a number of navis with descriptions and class types. Once the graphics and audio is loaded, the engine begins instantiating instances of each navi in a roster resource found in `NaviRegistration.h`

# Extending the player behavior

Every entity in the engine is controlled by an AI. Even the player uses a special AI state called `PlayerControlledState`. There will be some battle logic that your custom navi does not abide by. Maybe they have a boss-tier attack that allows them to move freely through the opponents side of the map. You will have to write this logic in yourself and the engine can load it instead of the default navi battle behavior.

TODO

# Debugging

The engine will try and fill in missing items but adding custom code isn't always easy. See the output log files for any errors loading your files. Run in a debugger to catch any exceptions thrown during run-time.

Be sure to always set the deferred class loader for the `NaviInfo` object. Otherwise you'll have a sudden crash over a null pointer exception.