# Create a new Enemy

The engine is designed with new programmers in mind. There are building blocks of code to help development. To create a new enemy, we must extend the `Character` class.

A character is an entity in the battle field that can be **Hit** and can have **Health** and will often be **Animated**. 

Let's begin by building a Canodumb 

```
#include "bnCharacter.h
#include "bnTextureResourceManager.h"
#include "bnAnimationComponent.h"

class Canodumb : public Character {

};
```

We want to be able to see the character on the field so we'll need to draw textures to the screen. We include "bnTextureResourceManager.h" to include the features we want. But our texture is actually an animation of frames so we'll need to load the animation too. Add "bnAnimationComponent.h" and we'll see how to configure the character for animation.

Let's define the character it the class's constructor. We want to give it a name, base HP, and load the graphics.

```
#define RESOURCE_PATH "resources/mobs/canodumb/canodumb.animation"

Canodumb::Canodumb(Rank _rank)
  : animationComponent(this), Character(_rank) {
  SetTeam(Team::BLUE);
  SetHitHeight(50);
  setTexture(*TEXTURES.GetTexture(TextureType::MOB_CANODUMB_ATLAS));
  setScale(2.f, 2.f);
  SetHealth(60);

  //Components setup and load
  animationComponent.Setup(RESOURCE_PATH);
  animationComponent.Load();
}
```

First, we point `this` character as the drawing target for the `animationComponent`. Basically saying "animate me". We then fill in the parent class constructor with `Character(_rank)`. Nothing special here. We need to double the scale to fit the resolution. 

For the graphic, we load the texture from the resource manager. Then animation component is pretty simple too. We give it a `RESOURCE_PATH` and tell it to load from the file. 

It was that easy, now we can see the canon.

The `Character` class has very specific functions that need to be defined in order to be complete:

```
  virtual void Update(float _elapsed);
  virtual const bool Hit(int _damage);
  virtual const float GetHitHeight() const;
```

`Update(float _elapsed)` is called every loop of the battle. This is where we'll make the new enemy virus come alive.

`Hit(int _damage)` is called whenever a `Spell` has entered the same tile as the character and invoked `Spell::Attack()` on it. There might be an enemy you want to be **invincible** so having this be defined by you is crucial to enable special behavior. For most cases, you'll want to subtract the health and this is where we will do that.

`GetHitHeight() const` is also unique in that not every Character has the same hitbox as their graphic. For large bosses you may want to signify that a bullet "hit" only in a specific region. Or in the case of mettaurs who are shorter than most weapons, that you in fact hit them.

Right now the Canodumb doesn't do anything. Let's have the Canodumb blow up when it's deleted.

```
const bool Canodumb::Hit(int _damage) {
  (GetHealth() - _damage < 0) ? SetHealth(0) : SetHealth(GetHealth() - _damage);
  return health;
}

void Canodumb::Update(float _elapsed) {
  // Explode if health depleted
  if (GetHealth() <= 0) {
    TryDelete();
  }

  Entity::Update(_elapsed);
}
```

Pretty simple. Every `Character` has a function called `GetHealth()` that returns the health. `TryDelete()` requests to remove the entity from the game. If everything works, after a couple of hits, Canodumb will dissapear. 

But that wasn't very exciting. We want to see it EXPLODE like everything else. The battle engine comes with a prefab for you to make this easy `ExplodeState<Any>` is a state object that will make any battle object blow up MMBN style and then remove it from play. It looks like this:

```
void Canodumb::Update(float _elapsed) {
  // Explode if health depleted
  if (GetHealth() <= 0) {
    this->StateChange<ExplodeState<Canodumb>>();
    this->LockState(); // Required
  }

  Entity::Update(_elapsed);
}
```

We need to tell the game to change the state to `ExplodeState` for the target `Canodumb`. `LockState()` prevents anything in the game from interrupting the explode state. This is possible if you have your enemy AI ALWAYS perform an animation when hit or if they get triggered to switch to an Attack State. We'll get more into States in a moment. First we need to enable this functionality.

Add `bnAI.h` to top of your class declaration. We need to extend Canodumb to use AI so the engine will let us use the state prefabs like `ExplodeState`.

```
class Canodumb : public Character, public AI<Canodumb> { 
...
};
```

And in the definition file

```
Canodumb::Canodumb(Rank _rank)
  : animationComponent(this), AI<Canodumb>(this), Character(_rank) {
   ...
};
```

Painlessly easy. Now if we ran the game, the canodumb will EXPLODE before being removed from the field.

It would be great to be able to see the health. Let's add a `MobHealthUIComponent` to the canodumb so we can see how much HP is left:

TODO

# Adding the Enemy to a Mob

# Creating Your Own Mobs

# Bosses
Once your boss is registered to Spawn in its own Mob, setting the engine to rank by Boss enemies is as simple as

`mob->ToggleBoss();`

This also changes the music played during the battle.

TODO