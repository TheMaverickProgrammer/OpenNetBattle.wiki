# Index
* [Command Line](https://github.com/TheMaverickProgrammer/OpenNetBattle/wiki/Creator-Guide#command-line)
* [Booting Into Battle-Only Mode](https://github.com/TheMaverickProgrammer/OpenNetBattle/wiki/Creator-Guide#booting-into-battle)
* [Battle-Only Mode With Chips](https://github.com/TheMaverickProgrammer/OpenNetBattle/wiki/Creator-Guide#starting-with-chips)
* Scripting Players _link coming soon_
* Scripting Player Forms _link coming soon_
* Scripting Chips _link coming soon_
* Scripting Enemies _link coming soon_
* Scripting Mobs _link coming soon_
* Scripting NCP blocks _link coming soon_
* Scripting Custom Areas _link coming soon_

# Command Line 
Run `Battlenetwork.exe -h` to see all the available flags for the built-in command-line tool and game.
![help](https://dl.dropbox.com/s/t82tfgeclbhfr3b/CLI_1.png)

To see what mods you have installed, along with their hash identifier, run `Battlenetwork.exe -i`

![installed mods](https://dl.dropbox.com/s/ub73d4sxv8tl32g/CLI_2.png)

Knowing what player and enemy mods you have installed will help in the next section

# Booting Into Battle

When testing your creations, it's easier to launch the game in "Battle Only" mode. This skips the overworld and other subsystems and loads a light weight version of the engine that runs a single battle scene. 

You can do this with the `-b` or `--battleonly` flag but you will need 2 other flags `--player=PLAYER_ID` and `--mob=MOB_ID`.

Replace `PLAYER_ID` with the reverse DNS identity from your `-i` output in the previous section. Do the same with a valid mob identity.

## Starting With Chips

To test your custom navi with chips or to test your custom chip, you must have chip mods installed. 
Then you need to create a text file that has the package ID of the chip followed by any single-letter code on a new line.
This text file will become your folder. **There are no chip restrictions while testing this way and you can have any code**.

Use the `--folder=path/to/text/file.txt` flag but change the path to a valid, relative location on disk to your text file.
If you did everything correctly, you will boot into a test battle with plenty of chips to test with!

![test folder](https://dl.dropbox.com/s/q5x5pvxtumzusc1/tools.png)

Note that the file reader ignores invalid lines so you can be sure whatever you enter will work OK!