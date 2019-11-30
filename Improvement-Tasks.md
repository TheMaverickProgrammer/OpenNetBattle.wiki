Here are technical heavy duty tasks that need to be done in order to improve the engine.

### 1) Decouple from SFML
SFML was a good start but the graphics pipeline and overall library support is limited. Consider moving to BGFX lib for graphics using SDL2 instead. This implies lots of refactoring for the scene node system and UIComponents that expect SFML render interfaces and objects.

### 2) Debug Tools -- Might be redundant when upgrading to BGFX and SDL2
One of the goals is to port to mobile devices. Because resources are low, mobile requires smart memory management and smarter drawing calls. We can also keep track of cycles between AI, Engine, Resource Loading, and Drawing to understand where our engine bottlenecks.

In some dev branches we have timers to see loading times and now include FPS in the title. We still need to see a graph viewer similar to how web browsers show network usage for every loaded object.
