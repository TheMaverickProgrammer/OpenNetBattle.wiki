# Coding Style
1. Functions and Classes are always **Capitalized**. Some libs use camel case (Swoosh and SFML). Tolerate them as much as possible.
2. [SOLID](https://medium.com/successivetech/s-o-l-i-d-the-first-5-principles-of-object-oriented-design-with-php-b6d2742c90d7) principles. I know some classes are not doing this, they should be refactored.
3. Long function names are better than cryptic function names
4. Doxygen-style documentation
5. Unless impossible, code implementation goes in `.cpp` file and declarations go in `.h` file.
6. Unless static type, no globals. Static types should be namespace-scoped by a class
7. Prefer elegant design over hacking it together "it just works". This is game engine, so API matters most.

# Always Welcome
Submitting accurate frame number for enemy/character movement/attacking/animations will help make the engine play more accurately. 

# TBD Planned Features
* ~~PvP multiplayer~~
* ~~custom sprites and chip scripts are downloaded by opponent~~
* ~~playable overworld~~
* ~~PvP Matchmaking lobbies~~
* Spectator mode
* In-game recordings

Items marked out ~~like this~~ are done