Here are the tasks that need to be done in order to improve the engine.

### 1) Refactor loading animations
Right now we have a TextureResourceManager who loads all the textures but its somehow an entity's sole responsibility to load and configure animation. Would make sense to have some sort of factory to hand the task to and receive a pointer to some animation. E.g.

```
Animation *AnimationFactory::Get(AnimationType _type) {
   switch(_type) {
     case AnimationType::METT_ATTACK:
       return new Animation(sf::Sprite(TextureResourceManager::Get(TextureType::METT_ATTACK), 4.0 seconds); 
     break;
     case AnimationType::MOB_MOVE:
       return new Animation(sf::Sprite(TextureResourceManager::Get(TextureType::MOB_MOVE), 3.0 seconds);
     break;
     ...
   }
   return nullptr;
}

// Later in Mett state
MettaurSwingAxe::Init(Mettaur* met) {
   met->SetAnimation(AnimationFactory::Get(AnimationType::METT_ATTACK));
}
```

### 2) Swap out delay timers and if-then conditions for a State Machine
#### See branch: [sfml-thor-upgrade](https://github.com/TheMaverickProgrammer/battlenetwork/tree/sfml-thor-upgrade) for a working implementation. This is not final.

[See this article](http://gameprogrammingpatterns.com/state.html) on object-oriented State Machines in C++.

Simple put, what we're really doing in the animation delay timers is 'waiting' for the next state. As seen in the video, changing animation speed breaks this system and we lose control over how to best describe new AI. By creating a class that accepts the entity as input we restrict the AI to one state context at a time. 

```
// Move up and down until you are in the same row as the target (player). Then swing axe.
class MettaurMoveToTarget : public EntityState {
   private:
      DirectionType direction; // UP, LEFT, RIGHT, DOWN ...
   void update(Mettaur* met) {
     assert(met->GetTarget());
     if(met->GetTile().GetY() != met->GetTarget->GetY()) {
       switch(direction){
         case DirectionType::UP:
           // TODO: assert that there is a free space to move up to...
           met->SetAnimation(AnimatonType::MOB_MOVE); // set anims here and play once
           met->SetTile(met->GetTile().GetX(), met->GetTile().GetY()-1);
         break;
         ...
       }
    } else {
      // We are in line with the target. Change State.
      met->SetState(new MettaurSwingAxe()); // Mettaur::SetState(EntityState* s) { s->Init(this); }
    }

    ...
};


// Wait until a particular frame to launch attack. 
// We can also use this to track counters
class MettaurSwingAxe : public EntityState {
  public:
    void Init(Mattaur* met) {
      met->SetAnimation(AnimationType::MOB_ATTACK);
    }

    void Update(Mettaur* met) {
      if(!met->AnimationIsOver()) {
       if(met->AnimationFrameIndex() == 5) {
         Spell* attack = new Wave(DirectionType::LEFT);
         met->GetField()->Add(attack);
       } 
      } else {
         met->SetState(new MettaurIdleState());
      }
   
      EntityState::Update(met); // Let defaults update met animation tick and other general entity behaviors...
    }

    // Mettaur::Hit(int damage) { this->state->Hit(this, damage); } <- could make this a virtual void and handle default damage logic
    void Hit(Mettaur* met, int damage) {
      // Counter frame
      if(met->AnimationFrameIndex() == 4) {
        met->TakeDamage(damage*2);
        met->Stun(2); // in seconds
        return;
      }

      EntityState::Hit(met, damage); // Let the default ops take normal damage
    }
}
```

As made in the comment above Hit(), a lot of default logic can be handled in the EntityState base class and make one call to parent for things that always happen the same way like being deleted. 

### 3) Use minimal dynamic casts
Dynamic casting is expensive and in some cases unavoidable. Since C++ has no immediate reflective operations about the class object, our best bet is to use `dynamic_cast`. In the main loop and in enemy update methods we over-use this operation. There needs to be a way to either force enemies to take in a `Player*` object at init or generalize the `Entity` class so that the function calls are the same.

### 4) Component Refactoring
At this time components are both used as misc. drawables and internal for UI. Both are called components and both are used wildly different. [See this article](http://gameprogrammingpatterns.com/component.html) about writing efficient, decoupled C++ components and re-write the entity classes to support new components. Some other ideas are:

* Entity monitoring -> Fire event when a particular entity is deleted. Minimizes dynamic casting in task #3 by decoupling the player from the Mettaur class complete
* Movement component -> Have various `FloatMove`, `FireMove`, `BasicMove` components that handle things like movement but also do extra stuff to their owner like take damage when walking on magma unless you have the `FireMove` component. 

### 5) Debug Tools 
One of the goals is to port to mobile devices. Because resources are low, mobile requires smart memory management and smarter drawing calls. As of now there's no immediate way to see FPS. This is one addition we can add. We can also keep track of cycles between AI, Engine, Resource Loading, and Drawing to understand where our engine bottlenecks.