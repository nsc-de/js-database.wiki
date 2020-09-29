## Overview
| fields             | functions                      |
|--------------------|--------------------------------|
| [#data](#data)     | [#set()](#set)                 |
| [#length](#length) | [#setDefault()](#setDefault)   |
|                    | [#setDefaults()](#setDefaults) |
|                    | [#get()](#get)                 |
|                    | [#getNormal()](#getNormal)     |
|                    | [#update()](#update)           |
|                    | [#contains()](#contains)       |

## Fields



### data
_(get & set)_
The data of the DatabaseObject
<br><br>


### length
_(get)_
Returns the size of the DatabaseObject
<br><br><br>


## Functions
### set()
Sets a value from the DatabaseObject

**parameters**<br>
**key** _the path to apply the value to_<br>
**value** _the value to apply to the given path_<br>

**returns** _the DatabaseArray itself, so you can chain operations like that_<br>
<br><br><br>


### setDefault()
Sets a default value from the DatabaseObject

**parameters**<br>
**key** _the path to apply the value to_<br>
**value** _the value to apply to the given path_<br>

**returns** _the DatabaseArray itself, so you can chain operations like that_<br>
<br><br>


### setDefaults()
Sets default values for the DatabaseObject

**parameters**<br>
**defaults** _an object containing all the default values_<br>

**returns** _the DatabaseArray itself, so you can chain operations like that_<br>
<br><br>


### get()
Gets a value from the DatabaseObject

**parameters**<br>
**key** _the path to apply the value to_<br>

**returns** _the value of the key_<br>
<br><br>


### getNormal()
Gets a value from the DatabaseObject normalizes it

**parameters**<br>
**key** _the path to apply the value to_<br>

**returns** _the normalized value of the key_<br>
<br><br>


### update()
Upates a value from the DatabaseObject

**parameters**<br>
**key** _the path to apply the value to_<br>
**update** _the funciton to update the value_

**returns** _the DatabaseArray itself, so you can chain operations like that_<br>
<br><br>


### contains()
Checks if the DatabaseObject contains a value

**parameters**<br>
**key** _the path to apply the value to_

**returns** _does the array contains the value_<br>
<br><br>