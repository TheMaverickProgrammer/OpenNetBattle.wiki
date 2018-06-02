Here are the tasks that need to be done in order to improve the engine.

### 1) Graphics!
Maverick can code like no tomorrow. What we could really use are extra hands making animations. Luckily Maverick made a tool to make animations stupid easy. Where to start? Add new enemies. Reach out to Maverick for the animation tool. It is cross-platform so you don't need to worry about your OS.

![animation editor preview](https://photos-3.dropbox.com/t/2/AAC1pfB5VQjWeFJ4FBDH6mkQlJhAiE4fVy0UnWzVEpbGrA/12/1333628/png/32x32/3/1527415200/0/2/editor1.png/EOWhkAEY9-T74AQgBygH/UMW-PEJLcR99VDnXdubeFSlOkvJDm08Rbzry_ScYwqo?dl=0&preserve_transparency=1&size=1280x960&size_mode=3)

### 2) Controller Support
I used a Hard Candy X-Box Controller to debug the gamepad support. There's lots of other controllers I am sure will need custom support as well.

Solve this by checking by vendor id and product id. You will need to print these values to console= and write them down. You can see that code in [bnChronoxConfigReader.h line 78](https://github.com/TheMaverickProgrammer/battlenetwork/blob/841e04a66b271dfce69c9f1c79a748d92adc9150/BattleNetwork/bnChronoXConfigReader.h#L78).

```
unsigned int vendor = sf::Joystick::getIdentification(GAMEPAD_1).vendorId;
unsigned int product = sf::Joystick::getIdenfitication(GAMEPAD_1).productId;

// Check if this vendor has a known product with button-mapping issues, then fix it...
```

### 3) Refactor loading animations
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

### 4) Use minimal dynamic casts
Dynamic casting is expensive and in some cases unavoidable. Since C++ has no immediate reflective operations about the class object, our best bet is to use `dynamic_cast`. In the main loop and in enemy update methods we over-use this operation. There needs to be a way to either force enemies to take in a `Player*` object at init or generalize the `Entity` class so that the function calls are the same.

### 5) Component Refactoring
At this time components are both used as misc. drawables and internal for UI. Both are called components and both are used wildly different. [See this article](http://gameprogrammingpatterns.com/component.html) about writing efficient, decoupled C++ components and re-write the entity classes to support new components. Some other component ideas are:

* Entity monitoring 
* * Fire event when a particular entity is deleted. Minimizes dynamic casting in task #3 by decoupling the player from the Mettaur class complete
* * Fire event when chip is used as some chips have nothing to do with the player. Player should have a chip UI listener as well as a UI.

* Movement component -> Have various `FloatMove`, `FireMove`, `BasicMove` components that handle things like movement but also do extra stuff to their owner like take damage when walking on magma unless you have the `FireMove` component. 

### 6) Debug Tools 
One of the goals is to port to mobile devices. Because resources are low, mobile requires smart memory management and smarter drawing calls. ~~As of now there's no immediate way to see FPS.~~ This is one addition we can add. We can also keep track of cycles between AI, Engine, Resource Loading, and Drawing to understand where our engine bottlenecks.

In some dev branches we have timers to see loading times and now include FPS in the title. We still need to see a graph viewer similar to how web browsers show network usage for every loaded object.

### 7) Refactor Drawable/DrawableLayers into Scene and SceneNodes

See [the official SFML docs](https://www.sfml-dev.org/tutorials/2.4/graphics-transform.php#object-hierarchies-scene-graph) on how to properly represent the SceneNode class.

As of now DrawableLayers are just containers of drawables. We need to be able to render a complete scene on top of another and register scenes with their parent scene node (SceneRoot). I battle the chip UI could be one scene. The battle itself another. In the game when the player enters chip select, the camera in the battle scene moves down slightly. This is impossible to do with the current pipeline.