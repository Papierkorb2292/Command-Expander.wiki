The variable system lets you create global variables, do various calculations with them and use them as parameters to a few commands.<br>
This version has a few problems including a lot of errors thrown when commands are run instead of when they are parsed, which is something that should be fixed in a second version (if one is ever made) along with some other problems like stricter types.<br>
To enable this system, you have to set the gamerule `command_expander:Variables` to `true` and likewise set it to `false` to disable it again.

# "Brief" Introduction

The only command specific to the variable system is the `/var` command, which will become available after enabling the variable system.

Every variable has a type that describes the kind of data, which will be stored in the variable. Currently, there are 13 different types to choose from and in this introduction, I'll go over the basics of some of them. For list and description of all types, see [Variable Types](#variable-types)

## Adding a variable

To add a variable, use the `/var add NAME TYPE` command and similarly, use the `/var remove NAME` command to remove it. A variable name is a unique namespaced id, where the first letter of the namespace or path can be any letter from A to Z (lower or upper case), the symbol $ or an underscore, and all following letters can be one of the already mentioned symbols, a dot or a digit from 0 to 9.<br>
An example name is: `kart_minigame_v2:player_amount` (Note that if the namespace is omitted (`players`), it'll default to `minecraft`)<br>
Let's insert that example name in the already mentioned command: `/var add kart_minigame_v2:player_amount TYPE`

This variable is supposed to store the amount of players, who are currently taking part in the minigame. We can use the type `int`, which stores a whole number from -2,147,483,648 to 2,147,483,647: `/var add kart_minigame_v2:player_amount int`. The command is now ready to be executed and will print the following: `Successfully added variable 'kart_minigame_v2:player_amount'`.

## Looking at the value of a variable

We can look at the current value of the variable using the `/var get` command. This command can do much more than just getting the value of a variable, but for now we can just add the variable name at the end (`/var get kart_minigame_v2:player_amount`) to get the current value, which is `null`, since we haven't assigned anything to it yet. To assign a value, we can use the `/var set <Target location> <Value>` command and use the variable's name as the target: `/var set kart_minigame_v2:player_amount VALUE`. `VALUE` can just be replaced with the number that we want to assign, like `0`: `/var set kart_minigame_v2:player_amount 0`.<br>
Running the `/var get kart_minigame_v2:player_amount` command from earlier now, will give you the value that you just assigned to it.

## Doing basic calculations with variables

That's probably not that impressive, since your already knew what value you assigned to the variable, so let's instead create a command, which will increase the value of the variable by one every time we call it. Firstly, we need the command for the setting the value again: `var set kart_minigame_v2:player_amount VALUE` and will now input something else for the value, which will, instead of being a fixed value, be the current value of the variable plus 1. This is actually very straightforward: All we need to do, is write the variable name, a plus sign, and the value we want to add: `/var set kart_minigame_v2:player_amount kart_minigame_v2:player_amount + 1`. If you want it cleaner, you can wrap the value in parentheses: `/var set kart_minigame_v2:player_amount (kart_minigame_v2:player_amount + 1)`. You can also do other operations, like subtract or multiplication by using the corresponding symbols.<br>
Like with mathematical expressions, you can add as many operations as you like and also use parentheses to do some operations before others. For example, we can also multiply the value by 2 after increasing it in the same command: `/var set kart_minigame_v2:player_amount (kart_minigame_v2:player_amount + 1) * 2`. The parentheses are needed here, because multiplication would otherwise be evaluated before the addition and thus result in just increasing the value of the variable by two.<br>
It's also possible to use other variables in these calculations and they can be used multiple times.<br>
These calculations are called Immediate Values, any Immediate Value can be used with the `/var get` command and there's a whole chapter for them [here](#immediate-values), but I'll also explain a bit more about them later in the introduction.
<br>
<br>
<br>
We can now increase and decrease the player amount, but the variable is still mostly useless, since the only way to get it is by using `/var get` and that also doesn't look nice. Instead, let's display the current amount of players in the actionbar using the `/title` command, which you'll need some knowledge in [JSON Text](https://minecraft.fandom.com/wiki/Raw_JSON_text_format#Java_Edition) for:

## Using a variable in JSON Text

To use a variable in a JSON Text, the `variable` property can be used, which specifies an Immediate Value that has to return a value of the `string` type, which stores a sequence of characters. To convert a number to a string, we can use the `toString` function, which is done by first typing `toString` and then putting the number in parentheses after it. This JSON Text will display the value of our `kart_minigame_v2:player_amount` variable: `{"variable":"toString(kart_minigame_v2:player_amount)"}`. It can be nicely displayed in the actionbar like so: `/title @a actionbar [{"text":"There is/are currently "},{"variable":"toString(kart_minigame_v2:player_amount)"}, {"text":" player(s)"}]`, which will show the player the following text: "There is/are currently 0 player(s)" (the number would be different when other values are stored in the variable).

This JSON Text also supports the `separator` property, which works like when displaying NBT in JSON Text, in case the Immediate Value returns multiple results (which I'll explain more about later).

## Type lowering

Let's say we have another variable of type `long`, which means that it can store whole numbers from -2^63 up to 2^63-1, and add it together with a variable of type `int`. In this case, the int variable will be converted to a long variable before the addition, because both operands of an operation need to be of the the same type and it's not possible to convert the long variable to an int variable, since it can hold many more values that wouldn't be representable with an int variable. That process of changing both operands to be of the same type is called type lowering.

Theres a specific order for type lowering such that for example the `int` type will always be lowered to the `long` type next. A full diagram of all types and how they are lowered can be found in the [Variable Types](#variable-types) section.

## Conditions with variables

Of course it's important to be able to conditionally run a command depending on the value of a variable. This can be done with `execute if|unless var ...`. This command first expects an Immediate Value, whose value will be tested. It then has two options (`any` and `all`), which will only become relevant later with multiple results of an Immediate Value; for now, both do the same. Afterwards, there are three different tests that can be done:
- `match VALUE` this checks whether the result of the first Immediate Value is equal to the result of the second
- `of_type TYPE` this checks whether the result of the Immediate Value is of the specified type, this includes if the result can be lowered to the specified type
- `in_range RANGE` this checks whether the double value of the result of the Immediate Value is in the specified range

Afterwards, the `execute` command can continue like normal.

If for example we want to run a command once the amount of players has reached ten, that can be done like so: ´execute if var kart_minigame_v2:player_amount any match 10`.

## Lists and streams

Let's say we want to also have a list of all the players that are currently taking part in the minigame. The `entity` variable type can store the UUID of any entity, but it can only save one entity at a time. This is where the `list` type comes into play, because it can store any amount of values. We also have to specify, which type will be saved in that list, which is done by adding the type (`entity`) in angle brackets: `list<entity>`.<br>
The following command adds a variable of that type with the id `kart_minigame_v2:players`: `/var add kart_minigame_v2:players list<entity>`

In an Immediate Value, a list can be specified in curly brackets. All entries in the curly brackets are Immediate Values themselves and need to be separated with a comma. Lists can also be added to get a list with all entries of the first list followed by all entries of the second list and be subtracted to get a list will all entries of the first list that aren't contained in the second list.

Suppose we want to put all players (`@a`) into that list. If we use that selector in the Immediate Value it will, since it doesn't have a limit=1 filter, return something called a stream, which means it can return multiple values at the same time (the players). It is important, that not all streams have multiple values, they can also be empty or only have one value. When streams only have one value, they still behave different to other single values:<br>
A stream in an Immediate Value can be of any type and it's also possible to do operations on it. If we have a stream in one operand and the other operand is a single value, the operation will be done for every value in that stream. If we have streams in multiple operands, the operation will be done, until one stream no longer has any next value. The `execute if|unless var` uses the `any|all` option to decide, whether only a single value has to match the condition or all values of it have to match the condition.

It's not possible to directly assign that stream to our list variable. Instead, we need to put all values of the stream in a list first by using the `collect` function. This is done by first typing `collect` and then putting the parameter, `@a`, in parentheses after it: `collect(@a)`<br>
That value can now be assigned to the variable and will update it to a list of all players, who are currently in the world.
<br>
<br>
Suppose we now want to send a message to all players in that list: Immediate Values can be used anywhere a selector can be used in commands by putting the Immediate Value in parentheses and replacing the selector with it. These Immediate Values have to either return an entity or a stream of entities, so we first need to get a stream of all entities in the list. Like with NBT Paths, this is done by adding `[]` after the list, so the Immediate Value to get all values in the variable would be `kart_minigame_v2:players[]`. Again similar to NBT Paths, an index can also be specified in the square brackets to get the value in list at that index. That index can also be any Immediate Value and, if the index is a stream, a stream of all the values in the list corresponding to the indices in the stream will be returned.<br>
Thus, to send a message to all players in the list, the following command can be used: `/tellraw (kart_minigame_v2:players[]) "The game will start soon"`

# Var command

The `/var` command is the only command specific to the variable system:

- `/var add <Var> <Type>` adds a new variable with the id `<Var>` and the type `<Type>`. It returns `1` when successfull.
- `/var remove <Path>` removes all variables targeted by the Variable Path `<Path>`. It returns the amount of removed variables.
- `/var get <Value>` outputs the result of the Immediate Value `<Value>` and returns the sum of the int values of the result (`0` for null values)
- `/var set <Path> <Value>` sets all variables targeted by the Variable Path `<Path>` to the values returned by the Immediate Value `<Value>`.<br>If a stream of variables is targeted but only a single value is returned, that value is assigned to all variables. If a stream of variables is targeted and a stream of values is returned, the variables are assigned one value each until no variables or values are left. An error is thrown when only a single variable is targeted but a stream of values is returned.
- `/var bind <Path> <Criteria>` binds all values targeted by the Variable Path `<Path>` with the specified criteria (see [Variable Bindings](#variable-bindings))
- `/var unbind <Path> <Criteria>` unbinds all values targeted by the Variable Path `<Path>` with the specified criteria (see [Variable Bindings](#variable-bindings))
- `/var list-namespaces` gives a list of all existing namespaces. Note that namespaces aren't deleted, even if they don't contain any variables, unless they are deleted from the world folder. Returns the amount of namespaces found
- `/var list <Namespace>` gives a list of all variables inside the specified namespace. Returns the amount of variables found
- `/var iterator <Path> <Iterator>` sets all targeted variables to the **same** created iterator

The following iterators can be created with `/var iterator` (All lengths must be plain positive integers):
- `rectangle <Axis> <Position> <Length1> <Length2> [hollow]`: Creates an iterator going through all positions in a rectangle starting at `<Position>` with the specified lengths. `<Axis>` specifies the coordinate that is the same for all positions. `<Length1>` and `<Length2>` are assigned to the remaining axis, where `Length1` is before `Length2` when listing the axis in alphabetical order. If `hollow` is added, only the one block wide edge is returned
- `ellipse <Axis> <Position> <Length1> <Length2> [hollow]`: Creates an iterator going through all positions in an ellipse where `<Position>` is one corner of the ellipse with the specified distances (lengths) to the opposite corner. `<Axis>` specifies the coordinate that is the same for all positions. `<Length1>` and `<Length2>` are assigned to the remaining axis, where `Length1` is before `Length2` when listing the axis in alphabetical order. If `hollow` is added, only blocks are returned, where blocks one further away from the center of the ellipse on both axis are not contained in the ellipse
- `cuboid <Position> <LenghtX> <LengthY> <LengthZ> [hollow]`: Creates an iterator going through all positions in a cuboid starting at `<Position>` with the specified lengths. If `hollow` is added, only the one block thick surface is returned
- `ellipsoid <Position> <LengthX> <LengthY> <LengthZ> [hollow]`: Creates an iterator going through all positions in an ellipsoid starting at `<Position>` with the specified distances (lengths) to the opposite corner. If `hollow` is added, only blocks are returned, where blocks one further away from the center of the ellipsoid on all three axis are not contained in the ellipsoid

# Variable Types

Every value is of one of the following types and can be casted to the same or other types, which means a new value of the specified type is created from the given value. How that is done depends on the type.<br>
A variable can only store variables of the type, that was specified when creating the variable. All assigned values are casted to it.<br>
All number types can be casted to each other.

<details>
<summary>Click to expand list of all types</summary>

| type | description |
| :-: | :-- |
| `byte` | Number: 8 bit signed integer | 
| `short` | Number: 16 bit signed integer. This type is also used to represent single characters |
| `int` | Number: 32 bit signed integer |
| `long` | Number: 64 bit signed integer |
| `float` | Number: 32 bit floating point |
| `double` | Number: 64 bit floating point |
| `entity` | A UUID. When casting to a number type, the least significant bits are used |
| `pos` | A three dimensional vector of double values. When casting to a number type, the squared distance to the origin is used. To access the three components, the `x`, `y` and `z` functions can be used |
| `list<T>` | An ordered list of values of any type T. It ends at the last entry, which isn't null.<br> When casting to a number type, the size is used. `list<short>` values can be casted to `string`s, where each character of the string has the value of the list entry. A `list<entry<K, V>>` value can be casted to a `map<K, V>` with all entries present in the list. A list can be casted to an iterator, which will cast and go through all values of the list at that time (later changes to the list don't affect the iterator) in order.<br> It is indexable with integers.<br> List values can be added to make a list with all values of the first list followed by all values of the second list and subtracted to make a list with all values of the first list which aren't present in the second list |
| `map<K, V>` | Maps values of type K to values of type V.<br> When casting to a number type, the amount of entries is used. Can be casted to a list of entries to get a list of all entries of the map, where the keys and values are casted accordingly. Can be casted to `iterator<entry<K, V>>`, which is equivalent to casting to a list first and then casting to that iterator.<br> It is indexable with values of type `K`.<br> Map values can be added to make a map with all entries of the first and second map. When both maps contain mappings for the same key, the second mapping will be used |
| `entry<K, V>` | Stores a pair of the values `K` and `V`. This is used when a map is represented as a list of entries, where the keys are of type `K` and the values of type `V`. When it is casted to a number, the number representation of the second value of it (of type `V`) will be used |
| `iterator<T>` |  Represents a series of values of T, which don't have to be calculated and stored all at once like in a list. Each value is only accessible once. When casting to a number type, the amount of values in the iterator is used. It can be casted to other iterators, which will apply that cast to all generated values of the iterator once they are requested. When values are requested from the new iterator, they will also be removed the old iterator and the other way around. Casting to the same iterator type will have no effect. An iterator can be casted to a list, which will go through and contain all values of the iterator. An iterator of entries can be casted to a map, which will contain all entries of the iterator casted to the according type. Later entries override earlier entries with the same key. After any successful casts to something other than an iterator, the iterator will be empty. When such a cast failed, all values up to and including the failing value will be removed. |
| `string` | Represents a sequence of characters, which can also be used in JSON Texts. It can be casted to a list of number variables, where each entry will represent the value of the according character in the string. Additionally, it can be casted to a number to get the length of the string |
</details>

## Type Lowering

Many operations need all operands to be of the same type. This is called Type Lowering and is done by looking up the least common ancestor in the graph below and casting to it. When the main types are the same, the children types will be Type Lowered too and if and only if they have no common ancestor, like with `list<int>` and `list<entry<int, int>>`, the Type Lowering of the parent type will continue (in the example, it would result in `int`)

```mermaid
graph LR;
    it[iterator&ltT&gt]
    map[map&ltK, V&gt]
    list[list&ltT&gt]
    entry[entry&ltK, V&gt]
    it --> |if T is entry&ltK, V&gt| map
    it --> |if T is not entry| list
    map --> |let T be entry&ltK, V&gt| list
    string --> |let T be short| list
    list --> int
    byte --> short
    short --> int
    int --> long
    entity --> long
    long --> float
    float --> double
    pos --> double
```

# Immediate Values

Immediate Values are used everywhere a variable command expects some value. They can do a few arithmetic and logical operations and also call many different functions. Like with mathematical expressions, Immediate Values can be put into parentheses, so everything inside the parentheses is calculated before operators affecting the result.<br>
Everything they do can be broken down into seven parts:
- Loading a value. This includes for example getting the value of a variable or loading a number that is part of the Immediate Value.
- Creating a list, map entry or map out of other values.
- Accessing the child of a value by using another value as an index
- Combining two values with an operator. This includes for example adding, subtracting or multiplying and is done by putting the according operator symbol in between the two values.
- Inverting a number
- Calling a function, which returns a value and can have other values as parameters
- Casting a value

## Loading a value

There are different kind of values that can be loaded:
- To load a variable, simply type the id of the variable (if no namespace is specified, it defaults to `minecraft`).
- To load a fixed number, directly type the number. If the number has a radix point, it defaults to `double`, otherwise `int`. All numbers can have signs. To specify a hexadecimal number, prefix it with `0x` (it can still have a radix point).  To specify a binary number, prefix it with `0b`. To specify an octal number, prefix it with `0`.<br>
To specify a number of type `long`, suffix it with `L` or `l`. The following suffixes only apply to decimal numbers: To specify a number of type `float`, suffix it with `F` or `f`. To specify a number of type `byte`, suffix it with `B` or `b`. To specify a number of type `short`, suffix it with `S` or `s`.
- To load a string, put it in double quotation marks. A string allows the same escaped characters as a single character.
- To load a single character, put it in single quotation marks. The following escaped characters are allowed: "\t", "\b", "\n", "\r", "\f", "\\", "\uXXXX" (With a four digit hexadecimal number XXXX), the escaped quotation mark.
- To load a null value, type `null`
- To load the entities a selector targets, type the selector. If the selector has the filter `limit=1`, it will return a single value or throw, if no entity was found. If the selector doesn't have that filter, a stream for all entities is returned.

## Putting values into another structure

To create a map entry, with the key `KEY` and the value `VALUE`, where `KEY` and `VALUE` are also Immediate Values, use the following: `{ KEY: VALUE }`<br>
To create a list with the elements `ENTRY_1`, `ENTRY_2`, ..., `ENTRY_N`, where all elements are also Immediate Values, use the following: `{ ENTRY_1, ENTRY_2, ..., ENTRY_N }`<br>
To create a map, create a list, whose contents are map entries. The result will automatically be made to a map with the according entries.

## Indexing

To index any indexable value (maps and lists), square brackets are put after the value. If the square brackets don't contain anything, all contents of the value are returned in a stream (entries for maps). If the square brackets contain an index value, that value will be casted to the index type of the value and the corresponding content of the indexable value is returned. If the index value is a stream, all elements of the stream will be looked up and a stream of the results is returned.

For lists of maps, a question mark can be put after an index of the `map` type, which means that all content that contains the same or more entries as the index is returned as a stream. This is similar to using a compound as index in NBT paths.<br>
Also for lists, two dots can be put after an index (unless it is already suffixed with `?`), to get all values with an index of that or higher in a stream.

## Operators

Immediate values support the following operators. Operators with a higher order are calculated first and all operators use Type Lowering. All bitwise operators only work with whole number types (`byte`, `short`, `int`, `long`)
| order | operators |
| --- | --- |
| 0 | `::` (the range operator, it returns a stream counting up from the integer value of the left operand to the integer value of the right operand in steps of 1 ) |
| 1 | `\|` (Bitwise-ORs both operands) |
| 2 | `^` (Bitwise-XORs both operands) |
| 3 | `&` (Bitwise-ANDs both operands) |
| 4 ||
| 5 ||
| 6 | `<<` (Bitwise-left-shifts the left operand by the right operand)<br>`>>`(Bitwise-right-shifts the left operand by the right operand) |
| 7 | `+` (adds both operands. Only for numbers, strings, lists, positions and maps)<br>`-` (subtracts the right operand from the left operand. Only for numbers, lists and positions) |
| 8 | `*` (multiplies both operands. Only for numbers and positions)<br>`/` (divides the left operand by the right operand. Only for numbers) |

## Inverting a number

To invert any number value, put a `-` in front of it.

## Calling a function

A function takes other Immediate Values as parameters and returns a new value according to the function. To call a function, write the function name and put all parameters separated by a comma in parentheses after it. Example: `min(1+2,2+3)` This will return the smaller value of both parameters (Type Lowered to a number), which results in `3` for the example. Almost all of Java's math functions are available (like `min`), some of Minecraft's helper functions (like `lerp`) and some functions specific to the variable system (like `key`).

<details>
<summary>Click to expand a list of all functions</summary>

A `DoubleUnary` function casts the input to `double` and returns a value of type `double`.<br>
A `DoubleBinary` function casts both inputs to `double` and returns a value of type `double`.<br>
A `FloatingPointUnary` function casts the input to the next floating point ancestor (`float` or `double`) in the Type Lowering graph and returns a value of that same type.<br>
A `FloatingPointBinary` function Type Lowers both inputs to the next floating point ancestor in the Type Lowering graph and returns a value of that same type.<br>
A `IntegerBinary` function Type Lowers both inputs to the next whole-number-type ancestor (`int` or `long`) in the Type Lowering graph and returns a value of that same type.<br>
A `StandardNumberBinary` function Type Lowers both inputs to the next number type ancestor (`int`, `long`, `float` or `double`) in the Type Lowering graph and returns a value of that same type.<br>
A `FloatingPointTernary` function Type Lowers all three inputs to the next floating point ancestor in the Type Lowering graph and returns a value of that same type.<br>

| function | description |
| --- | --- |
| sin(x) | `DoubleUnary`: Calls Java's `Math.sin` |
| cos(x) | `DoubleUnary`: Calls Java's `Math.cos` |
| tan(x) | `DoubleUnary`: Calls Java's `Math.tan` |
| asin(x) | `DoubleUnary`: Calls Java's `Math.asin` |
| acos(x) | `DoubleUnary`: Calls Java's `Math.acos` |
| atan(x) | `DoubleUnary`: Calls Java's `Math.atan` |
| radians(x) | `DoubleUnary`: Calls Java's `Math.toRadians` |
| degrees(x) | `DoubleUnary`: Calls Java's `Math.toDegrees` |
| exp(x) | `DoubleUnary`: Calls Java's `Math.exp` |
| log(x) | `DoubleUnary`: Calls Java's `Math.log` |
| log10(x) | `DoubleUnary`: Calls Java's `Math.log10` |
| sqrt(x) | `DoubleUnary`: Calls Java's `Math.sqrt` |
| cbrt(x) | `DoubleUnary`: Calls Java's `Math.cbrt` |
| ceil(x) | `DoubleUnary`: Calls Java's `Math.ceil` |
| floor(x) | `DoubleUnary`: Calls Java's `Math.floor` |
| rint(x) | `DoubleUnary`: Calls Java's `Math.rint` (Returns the closest double value to `x` that is equal to a mathematical integer. If two values are equally close, returns the even one) |
| sinh(x) | `DoubleUnary`: Calls Java's `Math.sinh` |
| cosh(x) | `DoubleUnary`: Calls Java's `Math.cosh` |
| tanh(x) | `DoubleUnary`: Calls Java's `Math.tanh` |
| expm1(x) | `DoubleUnary`: Calls Java's `Math.expm1` (Returns `e^x-1`. For values of `x` near 0, `expm1(x)+1 is closer to `e^x` than `exp(x)`) |
| log1p(x) | `DoubleUnary`: Calls Java's `Math.log1p` (Inverse for `expm1`: It calculates `ln(x+1)`) |
| round(x) | `FloatingPointUnary`: Calls Java's overload of `Math.round` according to the input type |
| nextUp(x) | `FloatingPointUnary`: Calls Java's overload of `Math.nextUp` according to the input type (Returns the next larger floating point number) |
| nextDown(x) | `FloatingPointUnary`: Calls Java's overload of `Math.nextDown` according to the input type (Returns the next smaller floating point number |
| getExponent(x) | `FloatingPointUnary`: Calls Java's overload of `Math.getExponent` according to the input type (The exponent of the floating point number) |
| ulp(x) | `FloatingPointUnary`: Calls Java's overload of `Math.ulp` according to the input type (Returns the size of an ulp of the argument. An ulp, unit in the last place, of a floating point value is the positive distance between this value and the value next larger in magnitude)|
| signum(x) | `FloatingPointUnary`: Calls Java's overload of `Math.signum` according to the input type (Returns `0` for `x == 0`, `1` for `x > 0` and `-1` for `x < 0` |
| wrapDegrees(x) | Wraps the angle `x` in degrees to the interval [-180, 180). Casts the input to the next compatible ancestor (`int`, `float` or `double`) in the Type Lowering graph and returns that same type. |
| IEEEremainder(f1, f2) | `DoubleBinary`: Calls Java's `Math.IEEEremainder` |
| atan2(a, b) | `DoubleBinary`: Calls Java's `Math.atan2` |
| pow(a, b) | `DoubleBinary`: Calls Java's `Math.pow` (Returns `a` to the power of `b`) |
| hypot(a, b) | `DoubleBinary`: Calls Java's `Math.hypot` (Returns `sqrt(x^2 + y^2)` without intermediate overflow or underflow) |
| floorDiv(a, b) | `IntegerBinary`: Calls Java's overload of `Math.floorDiv` according to the input type |
| floorMod(a, b) | `IntegerBinary`: Calls Java's overload of `Math.floorMod` according to the input type |
| min(a, b) | `StandardNumberBinary`: Calls Java's overload of `Math.min` according to the input type (Returns the smaller of the two parameters) |
| max(a, b) | `StandardNumberBinary`: Calls Java's overload of `Math.max` according to the input type (Returns the bigger of the two parameters) |
| copySign(magnitude, sign) | `FloatingPointBinary`: Calls Java's overload of `Math.copySin` according to the input type (Returns the first parameter with the same sign as the second) |
| nextAfter(start, direction) | `FloatingPointBinary`: Calls Java's overload of `Math.nextAfter` according to the input type |
| random() | Calls Java's `Math.random()` (Returns a `double` in the interval [0.0, nextDown(1.0)]) |
| abs(x) | Calls Java's overload of `Math.abs` according to the input type (Returns the absolute value of the input). Casts the input to the next number type ancestor (`int`, `long`, `float` or `double`) in the Type Lowering graph and returns a value of that same type |
| multiplyHigh(a, b) | Calls Java's `Math.multiplyHigh` (Returns the most significant 64 bits of a 128 bit multiplication of `a` and `b`). Type Lowers both parameters to `long` and returns a value of that same type |
| scalb(a, b) | Calls Java's overload of `Math.scalb` according to the input type (Returns `a * 2 ^ b` with only one rounding error). Type Lowers both parameters to the next floating point ancestor in the Type Lowering graph and returns a value of that same type |
| fma(a, b, c) | `FloatingPointTernary`: Calls Java's overload of `Math.fma` (Returns `a + b * c` with only one rounding error) |
| lerp(delta, start, end) | `FloatingPointTernary`: Calculates `start + delta * (end - start)` (linearly interpolates from `start` to `end` as `delta` goes from 0 to 1) |
| getLerpProgress(value, start, end) | `FloatingPointTernary`: Calculates `(value - start) / (end - start)` (returns the `delta` of `value = lerp(delta, start, end)` |
| toString(var) | Returns the string representation of `var` |
| collect(stream) | If `stream` is a single value, returns a list of only that value, otherwise returns a list containing all values of the stream |
| key(entry) | Returns the key of an entry |
| value(entry) | Returns the value of an entry |
| normalize(pos) | Returns a normalized position of the input (Divides by the length) |
| cross(pos1, pos2) | Returns the cross product `pos1 x pos2` |
| dot(pos1, pos2) | Return the dot product `pos1 * pos2` as `double` |
| it_copy(it) | Creates a copy of `it`, which is an iterator with the same parameters and the same amount of already consumed values at the time of calling the function. Afterwards, both iterators can be used independently and will return the same values in the same order |
| it_all(it) | Returns a stream going through all values left in the iterator |
| it_next(it) | Returns and therby removes the next element of the iterator |
| it_next(it, n) | Returns a stream of the next `n` values of the iterator, which are consumed when required by the stream |
| x(pos) | Returns the `x` coordinate of a position |
| y(pos) | Returns the `y` coordinate of a position |
| z(pos) | Returns the `z` coordinate of a position |
| all(v1, v2, v3, v4, ..., vn) | Returns a stream of all parameters. If a parameter is a stream itself, the resulting stream will go through all contents of that stream. Takes any amount of parameters |

</details>

## Casting a value

To cast a value to another type, put that type in parentheses in front of the value (Example: `(int){ 1, 2 }` or `(list<int>){ { 1, 2 }, { 3, 4 } }`).<br> Casts happen before any operators. 

# Variable Paths

Variable Paths make it possible to set or remove specific children of variables (for example some entries of a list) instead of the whole variable and are thus used in `/var set` and `/var remove`.<br>
The syntax is similar to Immediate Values, but they only allow indexing and functions that access children of a variable (`x`, `y`, `z`, `key` and `value`). The indices themselves can still be Immediate Values.

For example, the following command removes the second value in the `my_list` variable: `/var remove my_list[1]` (Removing a value in a list will effectively make it null).

Since the indices are still Immediate Values, it's possible that a Variable Path targets multiple values at the same time. If such a variable path is used in `/var remove` all targeted variables will be removed. If such a variable path is used in `/var set PATH VALUE` and the Immediate Value doesn't return a stream, that same value will be assigned to all targeted variables. If however the Immediate Value does return a stream, like with operations, the targeted variables will each be assigned one of the values of the returned stream, until there are no values or targeted variables left. It is not possible to assign a stream to a single variable.

# Variable Bindings

An important part of the variable system is the ability to update variables according to scoreboard criteria. Any number variable can bound to a scoreboard criterion and will update when the criterion is triggered by any player. Additionally, a map with entity keys and number values can be bound  to a scoreboard criterion and only the value that is mapped to the player, who triggered the criterion, will be updated.

The command `/var bind PATH CRITERIA` can be used to add variable bindings and `/var unbind PATH CRITERIA` to remove them. All indices in the path will only be computed once, when the command is executed. The value of the variable that the path uses can change and the binding will automatically update to the new value.<br>
Multiple criteria can be specified at the same time by using wildcards with `*`. For example `/var bind my_var minecraft.used:*` will bind the `my_var` variable to all criteria that start with `minecraft.used:`.

Note: In order for a variable to be bound, it must already have a value other than `null`.

# Outside usage of variables

These are the ways variables can be used outside of the `/var` command:

## Variables in JSON-Text

To use a variable in a JSON Text, the `variable` property can be used, which specifies an Immediate Value that has to return a value of type `string`. 

This JSON Text also supports the `separator` property, which works like when displaying NBT in JSON Text, in case the Immediate Value returns a stream.

Example: `/tellraw @s {"variable":"toString(5524-3232)"}`

## Variables in NBT

Every variable can be converted to an NBT Type and used when specifying NBT Data, by putting the Immediate Value as NBT value in parentheses. Example: `{some_data:(collect(my_list[1..]))}`

## Variables in Number Providers

Variables can be used in a Number Provider by specifying the type `command_expander:variable` and setting the `variable` property to an Immediate Value.<br>
The `reducer` property can be added to specify how a stream should be treated. Possible values for it are: `"sum"` (Uses the sum of all values of the stream), `"avg"` (Uses the average of all values of the stream), `"rnd"` (Uses a randomly chosen value of the stream). The entire stream is always used.<br>
The `target` property has to be added and specifies an entity from the loot context to be used as `@s` in the value.

Example predicate:
```json
{
  "condition": "value_check",
  "value": {
    "type": "command_expander:variable",
    "variable": "my_list",
    "target": "this"
  },
  "range": 3
}
```
This predicate checks whether the `my_list` variable has a length of `3`.

## Variables in conditions

Variables can be used in `execute` conditions: `execute if|unless var VALUE any|all CONDITION`. If `VALUE` returns a stream, `any|all` specifies, whether any or all values in that stream have to match the condition. It doesn't matter for other Immediate Values.

`CONDITION` can be one of the following:
- `match VALUE2`: If `VALUE2` is a single value, the other values have to be equal to it. If `VALUE2` is a stream, it has to contain the other values at least once.
- `of_type TYPE`: `TYPE` must be an ancestor of the values type in the Type Lowering graph.
- `in_range FLOAT_RANGE`: When casting the value to `double`, it must lie in the specified range.

Example: `execute if var my_list[] any match all(3, 4)` This checks, whether `my_list` contains anything with the value `3` or `4`.

## Variables in 'execute store'

Simply `execute store result|success PATH` will write the corresponding value of the `store` to all variables targeted by the path.

## Variables as arguments in commands

Any selector can be replaced by an Immediate Value in parentheses whose result has to be of type `entity`.<br>
Example: `/tellraw ((collect(@a) - {@s})[]) "You're not me"` This command sends a message to every player other than `@s`.

Any position or rotation argument can be replaced with an Immediate Variable returning a single value of type `pos`. Returning a stream is only possible for the following commands and may result in unexpected behavior when used anywhere else.
- `setblock`
- `tp|teleport` (position and rotation)
- `summon`
- `execute positioned|rotated|facing`

Additionally, the entity id of a `summon` command and function id of `function` or `schedule` command can be an Immediate Value whose result is casted to a string. Streams are allowed for `summon` and `function`, but not for `schedule`, where the usage of them results in a defined error.

