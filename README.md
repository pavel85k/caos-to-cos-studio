CAS SCRIPTING GUIDE
CAS Studio — Commands, Syntax and Examples
============================================================

1. WHAT IS CAS?
---------------

CAS is a small scripting language made for CAS Studio.
You write short, readable commands in a .cas script.
CAS Studio translates your CAS code into CAOS commands and sends
those commands to the running Creatures 3 / Docking Station engine.

CAS is NOT the full CAOS language.
It supports a limited set of commands and a few convenient shortcuts.

Basic example:

    each norn:
        vocab

This means:
- Find every Norn.
- Run the vocab command on each one.
- Finish the creature loop.

Indentation matters. Put the commands inside a block four spaces
(or one consistent indentation level) to show that they belong there.


2. BASIC WRITING RULES
----------------------

Command names are written in English-style lowercase.

Examples:

    vocab
    lifespan
    age.up 1
    set.creature adult

Text must be inside double quotes:

    say "Hello!"
    console "Script started"
    ui.text "Ready"

Numbers are written without quotes:

    chem 125 1
    teleport 500 700
    time.speed 2

Use # for comments. CAS ignores the comment text:

    # This is a comment
    vocab

A command ending with a colon (:) starts a block:

    each norn:
        vocab


3. CREATURE GROUPS: each
------------------------

Use each to run commands on a group of creatures.

Syntax:

    each GROUP:
        COMMAND

Supported groups:

    each creature:
        vocab

    each norn:
        vocab

    each grendel:
        vocab

    each ettin:
        vocab

Meaning:
- creature = all matching creatures
- norn = Norns
- grendel = Grendels
- ettin = Ettins

The loop automatically ends with the CAOS NEXT command.
Do not write NEXT yourself.

Nested each blocks are not supported.


4. CREATURE COMMANDS
--------------------

These commands act on a creature target.

vocab
    Teach the creature vocabulary.
    CAOS command generated: VOCB

say "TEXT"
    Make the creature say text.
    Example:
        say "Hello, world!"

set.creature STAGE
    Move the creature forward to the requested life stage.
    Supported stages:
        baby
        child
        adolescent
        youth
        adult
        old
        ancient

    Example:
        set.creature adult

    IMPORTANT:
    This command does not freeze age and does not make a creature
    permanently adult. It advances the creature to the requested
    stage; it does not reverse an older creature to a younger stage.

age.up NUMBER
    Advance the creature by a number of age stages.
    Allowed number: 1 to 6.
    Example:
        age.up 1

lifespan
    Apply the CAS shortcut for chemical 125 with amount 1.
    Generated CAOS:
        chem 125 1

chem CHEMICAL_ID AMOUNT
    Apply a chemical amount to the current creature.
    Chemical ID must be from 0 to 255.
    Example:
        chem 125 1

    CAS checks the number format and ID range. It does not check
    whether a chemical has the effect you expect.

teleport X Y
    Move the creature to coordinates X and Y.
    Example:
        teleport 500 700

rename "NAME"
    Change the creature's name.
    Example:
        rename "Nora"

kill.creature
    Kill the current creature.
    CAUTION: This is destructive. Use only when you really mean it.

kill.body
    Run the body-kill command sequence.
    CAUTION: This is destructive.


5. CONDITIONS: if / elif / else
-------------------------------

Use if to test creature information.

Supported values:

    creature.age
    creature.sex
    creature.species
    creature.name

Supported comparison operators:

    ==
    !=
    <
    <=
    >
    >=

Use and / or to combine tests.

Age stages can be written as names:

    baby
    child
    adolescent
    youth
    adult
    old
    ancient

Example:

    each norn:
        if creature.age == adult:
            say "I am an adult"

Example with more than one condition:

    each creature:
        if creature.sex == female and creature.age >= adult:
            vocab

Example with else:

    each norn:
        if creature.sex == male:
            say "Hello!"
        else:
            say "Hi!"

Example with elif:

    each norn:
        if creature.age == baby:
            say "Baby"
        elif creature.age == adult:
            say "Adult"
        else:
            say "Other age"

Species names supported in conditions:

    norn
    grendel
    ettin

Sex names supported in conditions:

    male
    female

IMPORTANT:
- Conditions must use the exact creature.* names shown above.
- The current CAS parser supports simple condition expressions.
- Do not assume that arbitrary CAOS expressions or every kind
  of parentheses are supported.
- A global if block targets a Norn in the current compiler.
  For predictable group-wide conditions, put if inside each.


6. RANDOMNESS: random / chance
------------------------------

random MINIMUM MAXIMUM
    Generate a random integer and store it in CAOS variable va00.
    Example:
        random 1 6

    CAS also asks the engine to print/poll the value through
    the debug output stream. It does not behave like a normal
    Python variable assignment.

chance PERCENT:
    Run an indented block with the given percentage chance.
    Allowed percentage: 0 to 100.

Example:

    each norn:
        chance 25:
            say "Lucky day!"

This means the block has a 25 percent chance to run for each
Norn processed.


7. TIME CONTROL
---------------

time.speed VALUE
    Change the game speed using a value from 1 to 5.

Examples:

    time.speed 1
    time.speed 2
    time.speed 5

The compiler converts this value into a CAOS BUZZ interval.
It is not a direct time-scale multiplier.


8. WAITING: wait
----------------

wait SECONDS
    Pause the script for the given number of seconds, then run the
    next commands. The value can be a whole number or a decimal.
    There is no upper limit. Negative values are not allowed.

Examples:

    wait 2
    wait 0.5

    time.speed 1.5
    wait 2
    each norn:
        say "Two seconds have passed"

The game keeps running during the pause. CAS Studio stops sending
commands for that time and then continues. Each part of the script
before and after a wait is sent to the engine separately.

wait works:
- at the top level of a script,
- inside ui.button blocks.

wait does NOT work inside if, elif, else, chance or each blocks.
The compiler reports an error on that line, because those blocks are
sent to the engine as one unit.

Example of a button with a pause:

    ui.button "Say hello after 0.5 s":
        wait 0.5
        it say "Hello!"

There is currently no Stop button for a long wait. Keep waits short
while you test.


9. CAS STUDIO INTERFACE COMMANDS
--------------------------------

These commands affect the CAS Studio interface.
They do not create controls inside the Creatures game window.

console "MESSAGE"
    Write a message to the CAS Studio console.

ui.text "MESSAGE"
    Change the CAS Studio status/banner text.

ui.button "BUTTON LABEL":
    Create a local button in the CAS Studio panel.
    Put the button's CAS commands inside the indented block.

Example:

    ui.button "Teach all Norns":
        each norn:
            vocab

ui.box "BOX LABEL":
    Create a local UI box/group in the CAS Studio panel.
    Put UI elements inside the indented block.

Example:

    ui.box "Norn tools":
        ui.button "Teach Norns":
            each norn:
                vocab

The button runs its block when clicked.
The UI is part of CAS Studio, not the game itself.


10. TARGETING: it
----------------

The optional word it can be placed before a creature command.

Example:

    it vocab
    it say "Hello"

In the current compiler, it is a shorthand that emits a Norn target
(TARG NORN) before the command when used outside an existing
creature loop.

IMPORTANT:
it does NOT currently read a selected creature ID from the game.
Do not assume it targets whichever creature you clicked in-game.

Inside each blocks, use the command directly:

    each norn:
        vocab

Do not use it inside each. The compiler rejects it there.


11. RAW CAOS
------------

raw "CAOS CODE"
    Insert a raw CAOS command string into the generated output.

Example:

    raw "dbg: outv va00"

Use this only when you know the CAOS syntax.
The raw command must fit on one quoted line.
CAS does not validate the CAOS command itself.


12. SPAWNING AGENTS
------------------

Syntax:

    spawn.agent FAMILY GENUS SPECIES X Y

Example format:

    spawn.agent 4 1 0 500 700

Arguments:
- FAMILY: numeric family value
- GENUS: numeric genus value
- SPECIES: numeric species value
- X: horizontal position
- Y: vertical position

All five arguments must be integers.
The compiler checks that the numeric values are not negative.
It does not verify that the classifier values match an installed breed.
Use verified values for your game and breed.


13. COMPLETE EXAMPLES
---------------------

Example A — Teach every Norn:

    each norn:
        vocab


Example B — Make all Norns adults and teach them:

    each norn:
        set.creature adult
        vocab


Example C — Teach all three creature families:

    each norn:
        vocab

    each grendel:
        vocab

    each ettin:
        vocab


Example D — Give adult female Norns a greeting:

    each norn:
        if creature.age >= adult and creature.sex == female:
            say "Hello!"


Example E — Add a button to CAS Studio:

    ui.button "Teach all creatures":
        each creature:
            vocab


14. COMMON ERRORS
-----------------

ERROR: Unknown command
WHY: The command is not implemented in the current CAS compiler.
FIX: Check this guide or use raw for a CAOS command you know.

ERROR: Block body expected
WHY: A line ending with : has no indented body.
FIX: Add one or more indented commands below it.

ERROR: Unexpected indent
WHY: A line is indented when no block expects it.
FIX: Check the indentation level.

ERROR: Number expected
WHY: A command argument must be numeric.
FIX: Write 5, not "five".

ERROR: Text in quotes expected
WHY: A text argument must use double quotes.
FIX: Write say "Hello".

ERROR: wait cannot be used inside if, chance or each
WHY: The wait pause is sent between separate parts of the script,
     and these blocks are sent to the engine as one unit.
FIX: Move wait outside the block, or put it at the top level.

ERROR: each cannot be nested
WHY: The current compiler does not support an each block inside another each.
FIX: Use one each block at a time.

ERROR: it is not allowed inside each
WHY: it is not supported inside creature enumeration.
FIX: Remove it and use the command directly.


15. IMPORTANT LIMITATIONS
-------------------------

CAS is a small helper language, not a complete CAOS replacement.

The current compiler supports only the commands documented here.
It does not provide full access to every CAOS feature.

For example, a command such as:

    love
    reproduce

is NOT a built-in CAS command in the current compiler.
Use a verified CAOS command through raw only if you know its syntax.

Always test unfamiliar commands on a safe test world first.
Use the CAS Studio "View CAOS" feature to inspect what your script
will send to the game before running it.


16. QUICK COMMAND CHEAT SHEET
-----------------------------

each norn:                 Loop through all Norns
each grendel:              Loop through all Grendels
each ettin:                Loop through all Ettins
each creature:             Loop through all creatures
vocab                      Teach vocabulary
say "Hello"                Make a creature speak
set.creature adult         Advance to adult stage
age.up 1                   Advance one age stage
lifespan                   Apply chemical 125 amount 1
chem 125 1                 Apply chemical 125 amount 1
teleport 500 700           Move creature to X/Y
rename "Nora"              Rename creature
if creature.age == adult:  Test age stage
chance 25:                 Run block with 25 percent chance
random 1 6                 Generate random value in va00
time.speed 2               Change game speed
wait 2                    Pause script for 2 seconds
console "Done"             Write to Studio console
ui.text "Ready"            Set Studio banner
ui.button "Run":           Add a Studio panel button
ui.box "Tools":            Add a Studio panel box
raw "CAOS CODE"            Insert raw CAOS
spawn.agent F G S X Y      Spawn using numeric classifier values

END OF CAS SCRIPTING GUIDE
