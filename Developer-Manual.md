# The Developer Manual

# Table of Contents
1. [Preliminary DataTypes](#LINK)
2. [The Object Structure](#Objects)
3. [ ]( )

#<a name ="Types"></a>
## Preliminary DataTypes

<a name = "type_t"></a>
### The `type_t` datatype

This datatype represents what "type" of [object](#LINK) exists in the application.\
There are 7 types of objects in this application.

type `location` - Corresponds to a [stage](#LINK) in which the user is permissible to visit.\
type `visible_object` - Corresponds to [visible object](#LINK) in which the user may observe via the [Look Around Command](#LINK).\
type `hidden_object` - These type of objects can only be accessed via examining its parent `visible object` and then performing additional
commands, which are &nbsp;&nbsp;&nbsp;&nbsp;given in the parent object's [detailed_description](#LINK).\
type `usable object` - Corresponds to objects that are [usable](#LINK).\
type `puzzle` - This datatype corresponds to an abstract puzzle, that must be in the solved [state](#State_t). Note this differs from the physical\
&nbsp;&nbsp;&nbsp;&nbsp;puzzle that the user sees. The physical puzzles are either of type `visible_object` or type `hidden_object`.

<a name = "State_t"></a>
### The `state_t` datatype

This datatype represents what is the present "state" of the [object](#Objects) of interest in the application.
These states are as follows:

`open` or `closed` - These states are only valid for doors. Doors are of `visible_object` datatype, and need to be in the `open` state for the user to successfully [move](#link) &nbsp;&nbsp;&nbsp;&nbsp;from one `location` to another. Conversely, the `closed` state prohibits  the user from doing so.

`confined` or `unrestricted` - These states are only valid for stages, which have data type `location`. The `confined` state means that the user is unable to move\
&nbsp;&nbsp;&nbsp;&nbsp; from that `location`. If the stage has an `unrestricted` state, then the user is able to move from that stage at their leisure.

`solved` or `unsolved` - These states are only valid for puzzles. If the puzzle is incomplete, then it has an `unsolved` state. Upon the completion of a puzzle from the\
&nbsp;&nbsp;&nbsp;&nbsp;user, the state is to be changed to `solved`.

`hidden` or `revealed` - These states are only valid for keys. Keys can only be in the `visible` state after completion of all the puzzle for its corresponding stage.\
&nbsp;&nbsp;&nbsp;&nbsp;If the puzzles are not completely solved in the stage, then the key will remain in the `hidden` state. Keys in the `hidden` state may not be obtained by the user via the\
&nbsp;&nbsp;&nbsp;&nbsp;`get` command.

`used` or `unused` - These states are only valid for hints for puzzles. If the user [asks for a hint](#link) when they are solving a puzzle, the puzzle's corresponding hint will\
&nbsp;&nbsp;&nbsp;&nbsp;change from state `unused` (default)  to `used`. Upon completion of the Virtual Escape Room, these amount of hints in the `used` shall impact the final prize the user\
&nbsp;&nbsp;&nbsp;&nbsp;receives. 

`regular` - This state is a generic state that has no physical significance or meaning.

# <a name="Objects"></a>
## The Object Structure

An 'object' datatype is comprised of 6 fields. In order, they are:
* `const char *description` - If this is a [visible object](#type_t) type, then this is the description returned via the [look around](#www.google.com) command.
* `const char *tag` - 


0. 

This source code of this project is split into 6 parts:

1. `main.c`: Main file

Contains the all-important main function, as well as the input prompt and a game cleared checker. The main functions contains the main game loop, get and act player input, then check if the level is cleared.

2. `object`: Object definitions

Contains type definitions, as well as information about items in the game, through the global `objs` object array.

3. `arghandling`: Argument handling

Contains functions to identify which objects some actions refer to.

4. `execution`: Action execution definitions

Contains functions act on the actions as provided by the user, such as opening doors (`execute_open`), using items (`execute_use`), and printing a help message (`execute_help`).

5. `helper`: Helper functions

Contains functions useful for the entire program, such as printing and tallying the objects at a given location of a given type (`list_objects_at_location`)

6. `parsenexec`: Parser and action executor

Contains functions to parse user input and execute the actions given, by matching on the tokens given in the input.

7. `puzzle`: Puzzle logic

Contains functions which run the various puzzles throughout the game.

## Build instructions

Refer to the `README` for how to build and run this game.