Here are technical heavy duty tasks that need to be done in order to improve the engine.

### 1) Writing the scripting engine using Sol2 and Lua
Scripting will reduce the barrier of entry to make content. Less C++ content means smaller engine size and that would be better on everyone's HD. 

Chips need to be scripted first. They are more than less decoupled from the engine which means adding scripting support will be easier. Sol2 is the best lua binding library for this task.

### 2) Decouple from SFML
SFML was a good start but the graphics pipeline and overall library support is limited. Consider moving to BGFX lib for graphics using SDL2 instead. This implies lots of refactoring for the scene node system and UIComponents that expect SFML render interfaces and objects.

### 3) Debug Tools -- Might be redundant when upgrading to BGFX and SDL2
One of the goals is to port to mobile devices. Because resources are low, mobile requires smart memory management and smarter drawing calls. We can also keep track of cycles between AI, Engine, Resource Loading, and Drawing to understand where our engine bottlenecks.

In some dev branches we have timers to see loading times and now include FPS in the title. We still need to see a graph viewer similar to how web browsers show network usage for every loaded object.
