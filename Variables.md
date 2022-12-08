The variable system lets you create global variables, do various calculations with them and use them as parameters to a few commands.<br>
This version has a few problems including a lot of errors thrown when commands are run instead of when they are parsed, which is something that should be fixed in a second version (if one is ever made) along with some other problems like stricter types.<br>
To enable this system, you have to set the gamerule `command_expander:Variables` to `true` and likewise set it to `false` to disable it again.

# "Brief" Introduction

The only command specific to the variable system is the `/var` command, which will become available after enabling the variable system.

Every variable has a type that describes the kind of data, which will be stored in the variable. Currently, there are 13 different types to choose from and in this introduction, I'll go over the basics of some of them. For list and explanation of all types, see [Variable Types](#variable-types)

## Adding a variable

To add a variable, use the `/var add NAME TYPE` command. A variable name is a unique namespaced id, where the first letter of the namespace or path can be any letter from A to Z (lower or upper case), the symbol $ or an underscore, and all following letters can be one of the already mentioned symbols, a dot or a digit from 0 to 9.<br>
An example name is: `kart_minigame_v2:player_amount` (Note that if the namespace is omitted (`players`), it'll default to `minecraft`)<br>
Let's insert that example name in the already mentioned command: `/var add kart_minigame_v2:player_amount TYPE`

This variable is supposed to store the amount of players, who are currently taking part in the minigame. We can use the type `int`, which stores a whole number from -2,147,483,648 to 2,147,483,647: `/var add kart_minigame_v2:player_amount int`. The command is now ready to be executed and will print the following: `Successfully added variable 'kart_minigame_v2:player_amount'`.

## Looking at the value of a variable

We can look at the current value of the variable using the `/var get` command. This command can do much more than just getting the value of a variable, but for now we can just add the variable name at the end (`/var get kart_minigame_v2:player_amount`) to get the current value, which is `null`, since we haven't assigned anything to it yet. To assign a value, we can use the `/var set <Target location> <Value>` command and use the variable's name as the target: `/var set kart_minigame_v2:player_amount VALUE`. `VALUE` can just be replaced with the number that we want to assign, like `0`: `/var set kart_minigame_v2:player_amount 0`.<br>
Running the `/var get kart_minigame_v2:player_amount` command from earlier now, will give you the value that you just assigned to it.

## Doing basic calculations with variables

That's probably not that impressive, since your already knew what value you assigned to the variable, so let's instead create a command, which will increase the value of the variable by one every time we call it. Firstly, we need the command for the setting the value again: `var set kart_minigame_v2:player_amount VALUE` and will now input something else for the value, which will, instead of being a fixed value, be the current value of the variable plus 1. This is actually very straightforward: All we need to do, is write the variable name, a plus sign, and the value we wan't to add: `/var set kart_minigame_v2:player_amount kart_minigame_v2:player_amount + 1`. If you want it cleaner, you can wrap the value in parentheses: `/var set kart_minigame_v2:player_amount (kart_minigame_v2:player_amount + 1)`. You can also do other operations, like subtract or multiplication by using the corresponding symbols.<br>
Like with mathematical expressions, you can add as many operations as you like and also use parentheses to do some operations before others. For example, we can also multiply the value by 2 after increasing it in the same command: `/var set kart_minigame_v2:player_amount (kart_minigame_v2:player_amount + 1) * 2`. The parentheses are needed here, because multiplication would otherwise be evaluated before the addition and thus result in just increasing the value of the variable by two.<br>
It's also possible to use other variables in these calculations and they can be used multiple times.<br>
These calculations are called immediate values, any immediate value can be used with the `/var get` command and there's a whole chapter for them [here](#immediate-values), but I'll also explain a bit more about them later in the introduction.
<br>
<br>
<br>
We can now increase and decrease the player amount, but the variable is still mostly useless, since the only way to get it is by using `/var get` and that also doesn't look nice. Instead, let's display the current amount of players in the actionbar using the `/title` command, which you'll need some knowledge in [JSON Text](https://minecraft.fandom.com/wiki/Raw_JSON_text_format#Java_Edition) for:

## Using a variable in JSON Text

To use a variable in a JSON Text, the `variable` property can be used, which specifies an immediate value. This JSON Text will display the value of our `kart_minigame_v2:player_amount` variable: `{"variable":"kart_minigame_v2:player_amount"}`. It can be nicely displayed in the actionbar like so: `/title @a actionbar [{"text":"There is/are currently "},{"variable":"kart_minigame_v2:player_amount"}, {"text":" player(s)"}]`, which will show the player the following text: "There is/are currently 0 player(s)" (the number would be different when other values are stored in the variable).

This JSON Text also supports the `separator` property, which works like when displaying NBT in JSON Text, in case the immediate value returns multiple results (which I'll explain more about later).

## Type lowering

Let's say we have another variable of type `long`, which means that it can store whole numbers from -2^63 up to 2^63-1, and add it together with a variable of type `int`. In this case, the int variable will be converted to a long variable before the addition, because both operands of an operation need to be of the the same type and it's not possible to convert the long variable to an int variable, since it can hold many more values that wouldn't be representable with an int variable. That process of changing both operands to be of the same type is called type lowering.

Theres a specific order for type lowering such that for example the `int` type will always be lowered to the `long` type next. A full diagram of all types and how they are lowered can be found in the [Variable Types](#variable-types) section.

## Conditions with variables

Of course it's important to be able to conditionally run a command depending on the value of a variable. This can be done with `execute if|unless var ...`. This command first expects an immediate value, whose value will be tested. It then has two options (`any` and `all`), which will only become relevant later with multiple results of an immediate value; for now, both do the same. Afterwards, there are three different tests that can be done:
- `match VALUE` this checks whether the result of the first immediate value is equal to the result of the second
- `of_type TYPE` this checks whether the result of the immediate value is of the specified type, this includes if the result can be lowered to the specified type
- `in_range RANGE` this checks whether the double value of the result of the immediate value is in the specified range

Afterwards, the `execute` command can continue like normal.

If for example we want to run a command once the amount of players has reached ten, that can be done like so: ´execute if var kart_minigame_v2:player_amount any match 10`.

## Lists and streams

Let's say we want to also have a list of all the players that are currently taking part in the minigame. The `entity` variable type can store the UUID of any entity, but it can only save one entity at a time. This is where the `list` type comes into play, because it can store any amount of values. We also have to specify, which type will be saved in that list, which is done by adding the type (`entity`) in angle brackets: `list<entity>`.<br>
The following command adds a variable of that type with the id `kart_minigame_v2:players`: `/var add kart_minigame_v2:players list<entity>`

Suppose we want to put all players (`@a`) into that list. If we use that selector in the immediate value it will, since it doesn't have a limit=1 filter, return something called a stream, which means it will return multiple values at the same time (the players).<br>
A stream in an immediate value can be of any type and it's also possible to do operations on it. If we have a stream in one operand and the other operand is a single value, the operation will be done for every value in that stream. If we have streams in multiple operands, the operation will be done, until one stream no longer has any next values. The `execute if|unless var` uses the `any|all` option to decide, whether only a single value has to match the condition or all values of it have to match the condition.

It's not possible to directly assign that stream to our list variable. Instead, we need to put all values of the stream in a list first by using the `collect` function. This is done by first typing `collect` and then putting the parameter, `@a`, in parentheses after it: `collect(@a)`<br>
That value can now be assigned to the variable and will update it to a list of all players, who are currently in the world.

# Variable Types
TODO

# Immediate Values
TODO