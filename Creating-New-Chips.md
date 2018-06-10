Because there are so many chips, it was best that they are read in from a database. This means chips can be scripted in and new ones can be made on the fly. 

# Creating a new chip entry
Open the library at `resources/database/library.txt` and add the following signature:

```
Chip name=<string> cardIndex=<integer> iconIndex=<integer> damage=<damage> type=<type> codes=<codes>
```

Every entry must be put in "quotes".
The `cardIndex` refers to the atlas of chips found in `resources/ui/chip_cards.png`. To add a new chip you'll need to open an image editor and make one with the correct dimensions `56px x 48px`.
The `iconIndex` is the same as `cardIndex`. It refers to the atlas of chip icons found in  `resources/ui/chip_icons.png`. 

Damage is self explanatory. However if your chip is a healing chip, set the damage to a negative value.

Here are the key types:
* Normal
* Electric
* Fire
* Water
* Wind
* Grass

If a chip is used on an enemy with the opposing type, the chip does x2 the damage.

Codes is a list of possible codes that this chip will be available as in game. E.g. *, A, B, C...
The list must be comma separated.

Here's an example:

```
# Lines beginning with a comment '#' are skipped
Chip name="Recov1" cardIndex="74" iconIndex="146" damage="10" type="Normal" codes="A,*"
```

# Register the chip with the ChipUseListener
The chip will show up in the game but is useless without being told -what- this chip does. We must register the name with the `ChipUseListener` class. Once this name appears in our callback, we detail how it affects the entities on the field (and even the field itself!)

TODO