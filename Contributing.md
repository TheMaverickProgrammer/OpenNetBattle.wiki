# Always Welcome
* Submitting accurate frame number for enemy/character movement/attacking/animations will help make the engine play more accurately. 

# In Progress
* N/A

# Here's What Was Left Over From  Summer 2018
* Scripting support for modders and non-programmers 
1. Chip scripting --> use Lua and Sol2
2. Enemy scripting
3. Playable character scripting
A few remaining items will have to wait until Dec 2019 when I pick up this project again. Here in about 2 weeks I'll merge master with all the work I've done since March and make the site go live. 
5. A better chip summon system -> I want to use time-based action list so that linking action sequences together has a predictable accumulative length. This will prevent poorly written summon sequences to hang the game (by never completing). The whole chip summons API itself is hackish and needs to be redesigned too.
6. New chip API. Chips should be able to digest the chips before and after them (for cases like Atk+10 or Wood chips that absorb other wood chips). I have a hackish one in place that simply checks for incoming names and is hard-coded. Chips need an API anyway if scripting is going to happen.
7. Scripting. Didn't touch much lua as much as I wanted to. Need to add support for this.
8. Refactored BattleScene. It is a huge mess. It began very simple and then I ended up using boolean flags for basic state management. Over time I learned there were more intermediate steps in the battle sequences and as such ended with too many booleans and timers. Some logic code is in the Draw() step because of the first design before we even use Swoosh Activity's. 

# Other
See the sidebar for [technical improvements](https://github.com/TheMaverickProgrammer/battlenetwork/wiki/Improvement-Tasks) that need to be made in the engine. 

***

# TBD Planned Features
_These really depend on how well the engine is received by the fans and how I'm feeling about the project once I've completed the above main tasks_

* PvP multiplayer
* custom sprites and chip scripts are downloaded by opponent
* playable overworld
* PvP Matchmaking lobbies
* Spectator mode
* In-game recordings