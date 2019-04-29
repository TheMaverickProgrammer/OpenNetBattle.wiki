Here are technical heavy duty tasks that need to be done in order to improve the engine.

### 1) Decouple from SFML
SFML was a good start but the graphics pipeline and overall library support is limited. Consider moving to BGFX lib for graphics using SDL2 instead. This implies lots of refactoring for the scene node system and UIComponents that expect SFML render interfaces and objects.

### 2) Controller Support -- Will be redundant when upgraded from SFML
I used a Hard Candy X-Box Controller to debug the gamepad support. There's lots of other controllers I am sure will need custom support as well.

Solve this by checking by vendor id and product id. You will need to print these values to console= and write them down. You can see that code in [bnChronoxConfigReader.h line 78](https://github.com/TheMaverickProgrammer/battlenetwork/blob/841e04a66b271dfce69c9f1c79a748d92adc9150/BattleNetwork/bnChronoXConfigReader.h#L78).

```
unsigned int vendor = sf::Joystick::getIdentification(GAMEPAD_1).vendorId;
unsigned int product = sf::Joystick::getIdenfitication(GAMEPAD_1).productId;

// Check if this vendor has a known product with button-mapping issues, then fix it...
```

### 3) Debug Tools -- Might be redundant when upgrading to BGFX and SDL2
One of the goals is to port to mobile devices. Because resources are low, mobile requires smart memory management and smarter drawing calls. We can also keep track of cycles between AI, Engine, Resource Loading, and Drawing to understand where our engine bottlenecks.

In some dev branches we have timers to see loading times and now include FPS in the title. We still need to see a graph viewer similar to how web browsers show network usage for every loaded object.
