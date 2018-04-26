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
MettaurAttackState::OnEnter(Mettaur& met) {
   met.SetAnimation(AnimationFactory::Get(AnimationType::METT_ATTACK));
}
```

### 2) Use minimal dynamic casts
Dynamic casting is expensive and in some cases unavoidable. Since C++ has no immediate reflective operations about the class object, our best bet is to use `dynamic_cast`. In the main loop and in enemy update methods we over-use this operation. There needs to be a way to either force enemies to take in a `Player*` object at init or generalize the `Entity` class so that the function calls are the same.

### 3) Component Refactoring
At this time components are both used as misc. drawables and internal for UI. Both are called components and both are used wildly different. [See this article](http://gameprogrammingpatterns.com/component.html) about writing efficient, decoupled C++ components and re-write the entity classes to support new components. Some other ideas are:

* Entity monitoring -> Fire event when a particular entity is deleted. Minimizes dynamic casting in task #3 by decoupling the player from the Mettaur class complete
* Movement component -> Have various `FloatMove`, `FireMove`, `BasicMove` components that handle things like movement but also do extra stuff to their owner like take damage when walking on magma unless you have the `FireMove` component. 

### 4) Debug Tools 
One of the goals is to port to mobile devices. Because resources are low, mobile requires smart memory management and smarter drawing calls. As of now there's no immediate way to see FPS. This is one addition we can add. We can also keep track of cycles between AI, Engine, Resource Loading, and Drawing to understand where our engine bottlenecks.