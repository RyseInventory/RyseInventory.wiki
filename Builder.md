The builder has many options. Some of them you have to include. For example, you always have to set the title. Then there are optional functions like closeAble that do not have to be called for every builder.

Here is a list of the functions that must be used:
* **#rows** or **#size**
* **#title**
* **#provider**
* **#manager**

## Example
_For #rows(3) you could have used #size(9*3)._

![](https://i.imgur.com/bzmLtCJ.png)

Here is a list of the functions that do not need to be used:
* **#delay**
* **#openDelay**
* **#period**
* **#closeAfter**
* **#ignoreClickEvent**
* **#clearAndSafe**
* **#identifier**
* **#listener**
* **#options**
* **#preventClose**
* **#preventTransferData**
* **#share**
* **#type**

To know what each function does and why you should use it, here is a table with a description.

| Function  | Description |
| ------------- | ------------- |
| rows  | with rows you can set how many rows the inventory should have. Should it have one row? Then you pass **#rows(1)**. **Maximum** are 6 rows.   |
| size  | size is the same as rows. Only here you pass the total size of the inventory again, just like when creating an inventory. You want an inventory with a size of 1 row? Pass #size(9).  |

