The builder has many options. Some of them you have to include. For example, you always have to set the title. Then there are optional functions like preventClose that do not have to be called for every builder.

Here is a list of the functions that must be used:
* **#rows** or **#size**
* **#title**
* **#provider**
* **#manager**

## Example
_For #rows(3) you could have used #size(9*3)._

![](https://i.imgur.com/bzmLtCJ.png)

_#build() at the end requires a JavaPlugin. Just pass an instance to your main class there._

Here is a list of the functions that do not need to be used:
* **#delay**
* **#openDelay**
* **#period**
* **#closeAfter**
* **#ignoreClickEvent**
* **#ignoreEvents**
* **#ignoredSlots**
* **#clearAndSafe**
* **#identifier**
* **#listener**
* **#options**
* **#preventClose**
* **#preventTransferData**
* **#type**
* **#fixedPageSize**
* **#titleHolder**
* **#loadDelay**
* **#loadTitle**
* **#close**
* **#animation**
* **#enableAction**
* **#disableUpdateTask**

To know what each function does and why you should use it, here is a table with a description. (v1.7.0)

| Function  | Description | Example |
| ------------- | ------------- | ------------- |
| animation  | Used to create a slide animation. More about this under Animation.
| disableUpdateTask  | Should be called if you do not implement the update method. This saves an unnecessary scheduler.
| ignoredSlots  | Can be used to allow players to add or remove their own items in some places. | #ignoredSlots(0,1,2,3,4)
| enableAction  | Can be used to e.g. allow SHIFT_CLICK as interaction instead of blocking it.
| titleHolder  | This method is used in conjunction with loadTitle(). The title passed in #titleHolder(String) is the inventory title for a short time. After the time specified in #loadDelay() has elapsed, the original title will be loaded in #title(String).   | The placeholder title could look like this: **#titleHolder("Placeholder Title")**
| loadTitle  | In this method you pass time and time type. After the time has expired, the original title is loaded.   | You want the title to load only after 5 Seconds? It could look like this: **#loadTitle(5, TimeSetting.SECONDS)**
| loadDelay  | With this method, you specify the time and time type. After the time has expired, the content of the inventory is loaded.   | You want the content to load only after 5 Seconds? It could look like this: **#loadDelay(5, TimeSetting.SECONDS)**
| rows  | with rows you can set how many rows the inventory should have. **Maximum** are 6 rows.   | Should it have one row? Then you pass **#rows(1)**.
| size  | size is the same as rows. Only here you pass the total size of the inventory again, just like when creating an inventory  | You want an inventory with a size of 1 row? Pass **#size(9)**. A normal chest inventory always has **9 slots per row**. You can't somehow use 3 slots so #size(3).
| title  | This function is self-evident. Just pass the inventory name.  | **#title("Main Inventory")**
| provider  | The provider enables the 2 methods within an interface. One method is optional and it is #update(Player, InventoryContents). The other method #init(Player, InventoryContents) is always implemented. Within this init method the user will be able to put all his items into the inventory.  | **#provider(new InventoryProvider() {])** After that implement methods.
| manager | The InventoryManager is only there to ensure that important data is loaded and that the events work properly.  | #manager(yourManager)
| delay | With this function you can adjust the delay of the scheduler. It is specified in seconds.  | If you want a scheduler that should start after 5 seconds, you pass **#delay(5)**.
| openDelay | This function opens the inventory with a delay. The transfer takes place in seconds.  | If you want the inventory to be opened in 10 seconds, you have to pass **#openDelay(10)**.
| period | With this function you can change the period of the scheduler. The transfer takes place in seconds.  | If you want a scheduler that ticks only every 10 seconds you pass **#period(10)**.
| closeAfter | With this function you can set after how many seconds the inventory should close automatically.   | Do you want the inventory to close after 1 minute? Pass **#closeAfter(60)**.
| ignoreClickEvent | This method can be used to ignore already defined InventoryClickEvent.   | If the InventoryClickEvent is ignored, you can also take the items out of the inventory.
| ignoreEvents | This method is used to disable individual events (e.g. InventoryDragEvent, because you want to be able to put the items dragged into the inventory).
| identifier | With an identification you can get the inventory back later via the InventoryManager.  | If you want to give your inventory the ID "Test" it would look like this: **#identifier("Test")**. Through the manager you can get the inventory. **InventoryManager#getInventory(Object)**.
| listener | With this function you can create your own events based on the inventory. Note that not all events will work.  | #listener(new EventCreator<>(InventoryClickEvent.class), Consumer);
| options | With #options you can pass some options. These options provide for a quiet use of the inventory.  | Don't want to take damage while you have the inventory open? **#options(InventoryOptions.NO_DAMAGE)**.
| type | With this method you can also use other inventories apart from CHEST. | You want a Hopper inventory? Just pass **#type(InventoryOpenerType.HOPPER)**.
| preventClose | With this function you can prevent players from closing the inventory. | 
| preventTransferData | If this method is used, data that has been cached is prevented from appearing on the next page. | 
| close | With the Close method you can decide when the inventory should be closed automatically for which action. |
| clearAndSafe | When the inventory is opened, the player inventory is saved and emptied. When the player closes the inventory, the data is loaded again.
| fixedPageSize | WSets a page size. This can be opened by a player at any time regardless of the items. | #fixedPageSize(4) The player can now open 4 pages.