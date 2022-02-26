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
| title  | This function is self-evident. Just pass the inventory name.  |
| provider  | The provider enables the 2 methods within an interface. One method is optional and it is #update(Player, InventoryContents). The other method #init(Player, InventoryContents) is always implemented. Within this init method the user will be able to put all his items into the inventory.  |
| manager | The InventoryManager is only there to ensure that important data is loaded and that the events work properly.  |
| delay | With this function you can adjust the delay of the scheduler. It is specified in seconds. For example, if you want a scheduler that should start after 5 seconds, you pass #delay(5)  |
