Here are the tasks that need to be done in order to improve the engine.

### 1) Controller Support
I used a Hard Candy X-Box Controller to debug the gamepad support. There's lots of other controllers I am sure will need custom support as well.

Solve this by checking by vendor id and product id. You will need to print these values to console= and write them down. You can see that code in [bnChronoxConfigReader.h line 78](https://github.com/TheMaverickProgrammer/battlenetwork/blob/841e04a66b271dfce69c9f1c79a748d92adc9150/BattleNetwork/bnChronoXConfigReader.h#L78).

```
unsigned int vendor = sf::Joystick::getIdentification(GAMEPAD_1).vendorId;
unsigned int product = sf::Joystick::getIdenfitication(GAMEPAD_1).productId;

// Check if this vendor has a known product with button-mapping issues, then fix it...
```

### 2) Debug Tools 
One of the goals is to port to mobile devices. Because resources are low, mobile requires smart memory management and smarter drawing calls. ~~As of now there's no immediate way to see FPS.~~ This is one addition we can add. We can also keep track of cycles between AI, Engine, Resource Loading, and Drawing to understand where our engine bottlenecks.

In some dev branches we have timers to see loading times and now include FPS in the title. We still need to see a graph viewer similar to how web browsers show network usage for every loaded object.

### 3) Refactor Drawable/DrawableLayers into Scene and SceneNodes

See [the official SFML docs](https://www.sfml-dev.org/tutorials/2.4/graphics-transform.php#object-hierarchies-scene-graph) on how to properly represent the SceneNode class.

As of now DrawableLayers are just containers of drawables. We need to be able to render a complete scene on top of another and register scenes with their parent scene node (SceneRoot). I battle the chip UI could be one scene. The battle itself another. In the game when the player enters chip select, the camera in the battle scene moves down slightly. This is impossible to do with the current pipeline.