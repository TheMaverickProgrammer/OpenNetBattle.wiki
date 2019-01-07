# Create a new Program Advance

PAs are cool and are the corner stone of MMBN. They're easy to put into the engine. Just like the chips, open the PA database at `resources/database/PA.txt` and add this signature:

```
PA name=<name> iconIndex="232" damage=<damage> type=<type>
	Chip name=<chip 1> code=<code>
        Chip name=<chip 2> code=<code>
        ...
        Chip name=<chip N> code=<code>
```

Refer to "How to Create a Chip" for documentation on these values. It's important to remember that these chips MUST be in order of how they should be selected otherwise the PA will not work. It's also important to note that there must be 2 or more chips in a PA recipe otherwise the PA is ignored. 

For best results use `iconIndex="232"` this is a star and is used to signify a special chip.

Example:

```
PA name="XtrmeCnnon" iconIndex="232" damage="600 type="Normal"
	Chip name="Cannon1" code="A"
	Chip name="Cannon1" code="B"
	Chip name="Cannon1" code="C"

PA name="LifeSwrd" iconIndex="232" damage="700" type="Normal"
	Chip name="Swrd" code="H"
	Chip name="WideSwrd" code="I"
	Chip name="LongSwrd" code="J"

PA name="Crzy Combo" iconIndex="232" damage="1000" type="Normal"
	Chip name="Barr200" code="X"
	Chip name="Invsble" code="Y"
	Chip name="Recov8" code="Z"

# Just for fun
PA name="Weaaaak" iconIndex="232" damage="1" type="Normal"
	Chip name="FireSwrd" code="*"
	Chip name="Bubble1" code="R"

# This will fail 
PA name="No Entry" iconIndex="232" damage="1" type="Normal"
	Chip name="Cannon1" code="A"
```

# Registering the PA chip in ChipUseListener
Just like our chips, the battle engine does not know what to do with this PA chip. The same steps are required to register and tell the battle engine how this chip affect enemies and the field.

The PA Chip is treated like every other chip in the engine. You must handle the chip in the ChipUseListener class the same way.