## Overview
| fields             | functions                    |
|--------------------|------------------------------|
| [#data](#data)     | [#set()](#set)               |
| [#length](#length) | [#setDefault()](#setDefault) |
|                    | [#get()](#get)               |
|                    | [#getNormal()](#getNormal)   |
|                    | [#update()](#update)         |
|                    | [#contains()](#contains)     |
|                    | [#push()](#push)             |

## Fields



### data
_(get & set)_
The data of the DatabaseArray
<br><br><br>


### length
_(get)_
Returns the length of the array
<br><br><br>


## Functions
### set()
Sets a value from the DatabaseArray

**parameters**<br>
**key** _the path to apply the value to_<br>
**value** _the value to apply to the given path_<br>

**returns** _the DatabaseArray itself, so you can chain operations like that_<br>
<br><br>


### setDefault()
Sets a default value from the DatabaseArray

**parameters**<br>
**key** _the path to apply the value to_<br>
**value** _the value to apply to the given path_<br>

**returns** _the DatabaseArray itself, so you can chain operations like that_<br>
<br><br>


### get()
Gets a value from the DatabaseArray

**parameters**<br>
**key** _the path to apply the value to_<br>

**returns** _the value of the key_<br>
<br><br>


### getNormal()
Gets a value from the DatabaseArray normalizes it

**parameters**<br>
**key** _the path to apply the value to_<br>

**returns** _the normalized value of the key_<br>
<br><br>


### update()
Upates a value from the DatabaseArray

**parameters**<br>
**key** _the path to apply the value to_<br>
**update** _the funciton to update the value_

**returns** _the DatabaseArray itself, so you can chain operations like that_<br>
<br><br>


### contains()
Checks if the DatabaseArray contains a value

**parameters**<br>
**key** _the path to apply the value to_

**returns** _does the array contains the value_<br>
<br><br>


### push()
Pushs a value into the DatabaseArray

**parameters**<br>
**...values** _the values to push into the array_

**returns** _the DatabaseArray itself, so you can chain operations like that_<br>