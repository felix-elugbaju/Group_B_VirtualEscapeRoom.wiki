# The Developer Manual

# Table of Contents
1. [Preliminary DataTypes](#LINK)
2. [The Object Structure](#Objects)
3. [ ]( )

#<a name ="Types"></a>
## Preliminary DataTypes

### The `type_t` datatype

This datatype is an enum which represents what "type" of [object](#LINK) exists in the application.
There are `7` types of objects in this application. 
type `location` - corresponds to a [stage](#LINK) in which the user is permissible to visit  
type `hidden_object` - corresponds to an object that is not TODO: EDIT THIS
type `visible_object` - corresponds to [visible object](#LINK) in which the user may observe via the [Look Around Command](#LINK)
type `usable object` - corresponds to objects that are usable. Most often, these are keys, and are used via the [Use Command](#LINK)
type puzze


# <a name="Objects"></a>
## The Object Structure

An 'object' datatype is comprised of 6 fields. In order, they are:
* `const char *description` - If this is a [visible object](#www.google.com) type, then this is the description returned via the [look around](#www.google.com) command.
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