Because there are so many chips, it was best that they are read in from a database. This means chips can be scripted in and new ones can be made on the fly. 

_Note: as of this time, scripting is not fully available. This tutorial pertains to writing the chip behavior in C++ and recompiling._

# Creating a new chip entry
Open the library at `resources/database/library.txt` and add the following signature:

```
Chip name=<string> cardIndex=<integer> iconIndex=<integer> damage=<damage> type=<type> codes=<codes>
```

Every entry must be put in "quotes".
The `cardIndex` refers to the atlas of chips found in `resources/ui/chip_cards.png`. To add a new chip you'll need to open an image editor and make one with the correct dimensions `56px x 48px`.
The `iconIndex` is the same as `cardIndex`. It refers to the atlas of chip icons found in  `resources/ui/chip_icons.png`. 

Damage is self explanatory. However if your chip is a healing chip, set the damage to a negative value.

Here are the key types:
* Normal
* Electric
* Fire
* Water
* Wind
* Grass

If a chip is used on an enemy with the opposing type, the chip does x2 the damage after resolving other attack properties.

Codes is a list of possible codes that this chip will be available as in game. E.g. *, A, B, C...
The list must be comma separated.

Here's an example:

```
# Lines beginning with a comment '#' are skipped
Chip name="Recov1" cardIndex="74" iconIndex="146" damage="10" type="Normal" codes="A,*"
```

# Register the chip with the ChipUseListener
The chip will show up in the game but is useless without being told -what- to do when this chip is used. We must register the name with the `ChipUseListener` class. Once this name appears in our callback, we detail how it affects the entities on the field (and even the field itself!)

There are a few ChipUseListener implementations. One is for enemies that can use the chip and another is for the player when they use a chip. They're both the same in execution. 

```
#pragma once

#include "bnAudioResourceManager.h"
#include "bnChipUseListener.h"
#include "bnPlayer.h"
#include "bnTile.h"
#include "bnAirShot.h"
#include "bnCannon.h"
#include "bnBasicSword.h"
#include "bnThunder.h"

class PlayerChipUseListener : public ChipUseListener {
private:
  Player * player;

public:
  PlayerChipUseListener(Player* _player) : ChipUseListener() { player = _player; }

  // Callback reports the chip data and the character that used it
  void OnChipUse(Chip& chip, Character& character) {
    // whenever we use a chip, it cancels charging 
    player->SetCharging(false);

    std::string name = chip.GetShortName();

    if (name.substr(0, 5) == "Recov") {
      player->SetHealth(player->GetHealth() + chip.GetDamage());
      AUDIO.Play(AudioType::RECOVER);

      auto onFinish = [this]() { this->player->SetAnimation(PLAYER_IDLE);  };

      player->SetAnimation(PLAYER_HEAL, onFinish);

    }
    else if (name == "CrckPanel") {
      Battle::Tile* top = player->GetField()->GetAt(player->GetTile()->GetX() + 1, 1);
      Battle::Tile* mid = player->GetField()->GetAt(player->GetTile()->GetX() + 1, 2);
      Battle::Tile* low = player->GetField()->GetAt(player->GetTile()->GetX() + 1, 3);

      if (top) { top->SetState(TileState::CRACKED); }
      if (mid) { mid->SetState(TileState::CRACKED); }
      if (low) { low->SetState(TileState::CRACKED); }

      AUDIO.Play(AudioType::PANEL_CRACK);
    }
    else if (name == "XtrmeCnnon") { 
      // Our PA chip
      Cannon* xtreme1 = new Cannon(player->GetField(), player->GetTeam(), chip.GetDamage());
      Cannon* xtreme2 = new Cannon(player->GetField(), player->GetTeam(), chip.GetDamage());
      Cannon* xtreme3 = new Cannon(player->GetField(), player->GetTeam(), chip.GetDamage());

      // The engine has some built in effects
      ENGINE.GetCamera()->ShakeCamera(25, sf::seconds(1));

      auto onFinish = [this]() { this->player->SetAnimation(PLAYER_IDLE);  };
      player->SetAnimation(PLAYER_CANNON, onFinish);
      AUDIO.Play(AudioType::CANNON);

      xtreme1->SetDirection(Direction::RIGHT);
      xtreme2->SetDirection(Direction::RIGHT);
      xtreme3->SetDirection(Direction::RIGHT);

      player->GetField()->OwnEntity(xtreme1, player->GetTile()->GetX(), 1);
      player->GetField()->OwnEntity(xtreme2, player->GetTile()->GetX(), 2);
      player->GetField()->OwnEntity(xtreme3, player->GetTile()->GetX(), 3);
    }
    else if (name == "Cannon") {
      Cannon* cannon = new Cannon(player->GetField(), player->GetTeam(), chip.GetDamage());
      auto onFinish = [this]() { this->player->SetAnimation(PLAYER_IDLE);  };
      player->SetAnimation(PLAYER_CANNON, onFinish);
      AUDIO.Play(AudioType::CANNON);

      cannon->SetDirection(Direction::RIGHT);

      player->GetField()->OwnEntity(cannon, player->GetTile()->GetX() + 1, player->GetTile()->GetY());
    }
    else if (name == "Swrd") {
      auto onFinish = [this]() { this->player->SetAnimation(PLAYER_IDLE);  };

      player->SetAnimation(PLAYER_SWORD, onFinish);

      BasicSword* sword = new BasicSword(player->GetField(), player->GetTeam(), chip.GetDamage());

      AUDIO.Play(AudioType::SWORD_SWING);

      player->GetField()->OwnEntity(sword, player->GetTile()->GetX() + 1, player->GetTile()->GetY());
    }
    else if (name == "LongSwrd") {
      auto onFinish = [this]() { this->player->SetAnimation(PLAYER_IDLE);  };

      player->SetAnimation(PLAYER_SWORD, onFinish);

      // Long Sword chip attacks two tiles ahead so we spawn a basic sword spell (hitbox)
      // with those properties on each tile
      BasicSword* sword = new BasicSword(player->GetField(), player->GetTeam(), chip.GetDamage());
      BasicSword* sword2 = new BasicSword(player->GetField(), player->GetTeam(), chip.GetDamage());

      AUDIO.Play(AudioType::SWORD_SWING);

      if (player->GetField()->GetAt(player->GetTile()->GetX() + 1, player->GetTile()->GetY())) {
        player->GetField()->OwnEntity(sword, player->GetTile()->GetX() + 1, player->GetTile()->GetY());
      }

      if (player->GetField()->GetAt(player->GetTile()->GetX() + 2, player->GetTile()->GetY())) {
        player->GetField()->OwnEntity(sword2, player->GetTile()->GetX() + 2, player->GetTile()->GetY());
      }
    }
    else if (name == "WideSwrd") {
      auto onFinish = [this]() { this->player->SetAnimation(PLAYER_IDLE);  };

      player->SetAnimation(PLAYER_SWORD, onFinish);

      BasicSword* sword = new BasicSword(player->GetField(), player->GetTeam(), chip.GetDamage());
      BasicSword* sword2 = new BasicSword(player->GetField(), player->GetTeam(), chip.GetDamage());

      AUDIO.Play(AudioType::SWORD_SWING);

      // When accessing index based memory it's best to check the item exists before acting on it
      // In this case, tiles may not exist outside of the grid the attack may normally do
      if (player->GetField()->GetAt(player->GetTile()->GetX() + 1, player->GetTile()->GetY())) {
        player->GetField()->OwnEntity(sword, player->GetTile()->GetX() + 1, player->GetTile()->GetY());
      }

      if (player->GetField()->GetAt(player->GetTile()->GetX() + 1, player->GetTile()->GetY() + 1)) {
        player->GetField()->OwnEntity(sword2, player->GetTile()->GetX() + 1, player->GetTile()->GetY() + 1);
      }
    }
    else if (name == "AirShot1") {
      auto onFinish = [this]() { this->player->SetAnimation(PLAYER_IDLE);  };

      player->SetAnimation(PLAYER_SHOOTING, onFinish);

      AUDIO.Play(AudioType::SPREADER);

      AirShot* airshot = new AirShot(player->GetField(), player->GetTeam(), chip.GetDamage());
      airshot->SetDirection(Direction::RIGHT);

      player->GetField()->OwnEntity(airshot, player->GetTile()->GetX() + 1, player->GetTile()->GetY());
    }
    else if (name == "Thunder") {
      auto onFinish = [this]() { this->player->SetAnimation(PLAYER_IDLE);  };

      player->SetAnimation(PLAYER_SHOOTING, onFinish);

      Thunder* thunder = new Thunder(player->GetField(), player->GetTeam());
      player->GetField()->OwnEntity(thunder, player->GetTile()->GetX() + 1, player->GetTile()->GetY());
    }
  }
};
```

So the chip listener reacts to a chip being used and spawns the proper entity or spell (hitbox) onto the proper tile. 

That's right, spawning entities. Everything on the grid is an entity. This includes effects like particles (Artifacts), attack hit boxes (Spells), Mobs (Enemies), and things like Rock Cube (Obstacles)

We can have chips spawn new enemies that play on our team for us. Just like the virus breeder chip from MMBN3. 

In fact, we're one implementation away from chip summons. More on registering chips for summons later.

# Support vs Non Support chips

TODO 

# Conclusion

In this section you learned how to:

1. Register chips with the database to be loaded
2. Write a ChipUseListener implementation
3. Spawn entities and attacks when your chip is used