_A SlotIterator is only used in conjunction with a Pagination._

But what does a simple SlotIterator look like and what functions do and what are needed?

## How to create a standard SlotIterator?

The standard SlotIterator always has this structure. The used methods need every SlotIterator.
_Apart from #startPosition(Integer) you can also use #startPosition(row, column)._

* **SlotIterator.builder()** is needed to call the builder.
* With **#startPosition(Integer)** you specify where the SlotIterator should start to put the elements in the pagination list into the inventory.
* With **#type(SlotIteratorType)** you simply specify whether the items should be set vertically or horizontally.
* Finally **#build()** to go from the builder to the SlotIterator.

_Don't forget to put the SlotIterator into pagination! More about this in the section Pagination. For more info [click here](https://github.com/Rysefoxx/RyseInventory/wiki/Pagination)_

_That's all! The standard SlotIterator is now ready :)_

![image](https://user-images.githubusercontent.com/59345967/189478238-89788b88-d8da-46b9-947d-205f3d21aa79.png)

## How to create a more "advanced" SlotIterator?
_This is an advanced SlotIterator. It doesn't look that advanced, does it?_

We have the structure of the standard SlotIterator. Only here we have optional functions in it.

* With **blacklist()** we simply tell it to skip these slots. No item will be placed there. We can pass a whole list as in the example or a single slot with **#addBlackList(Integer)**.
* Watch out! We have now used the **#endPosition()** function. If you told your pagination before how many elements per page are allowed, this specification doesn't count from now on.
* The elements from start to end are set per page. If you have 7 items in the list and start from 10 to 15, there will be 5 items on the 1 page, regardless if you did **#setItemsPerPage(3)**.
* When the SlotIterator has reached the end position, it starts again from the beginning until the end on the next page. It does this until all elements have been placed.

![image](https://user-images.githubusercontent.com/59345967/189478264-aefa3704-cdd0-4634-b693-cab6c56b5a73.png)

_Here is again a table with all functions for a good overview._

| Function  | Description |
| ------------- | ------------- |
| startPosition | This specifies where the SlotIterator should start placing elements.   |
| blackList | This is used to specify the places where no elements may be placed.   |
| addBlackList | The same as blackList only that here a single slot is passed.  |
| endPosition | Specifies how far the SlotIterator should go. If this function is used, the **Pagination#setItemsPerPage()** specification is ignored.  |
| type | Specifies how the elements should be placed. Either horizontally from left to right or vertically from top to bottom.  |

## How to create a SlotIterator with a Pattern?
**The pattern works only for EnderChests or Chests regardless of their size.**

The familiar SlotIterator structure is hardly recognizable.

* With the #define() method we specify the pattern. Every single line inside, represents one line in the inventory.
* As you can see in the picture, we have only 3 lines. As a result, we have an inventory with 3 rows with 9 columns each.
* With #attach() we enter a single frame. In this case O. With this we say, everywhere where an O is, an item should be placed.

![image](https://user-images.githubusercontent.com/59345967/174129473-914a41c0-1691-46a6-88d7-3774b2611b1d.png)

![jkl](https://user-images.githubusercontent.com/59345967/174130740-6428f8fc-5a2f-401f-bd55-b3c14f72491f.gif)

* As you can see, 13 items were placed based on the pattern. (If we had said 5 items per side, there would have been only 5 items in the end. The item is then placed on the next page.)
* If we calculate 13 / 6, because 13 items I add and 6 items per page, we get a value of 2.16. This results in 2 full pages and 1 page for the rest.

_And that's all :) The pagination can now be built according to your wishes._

_Here is again a table with all functions for a good overview._

| Function  | Description |
| ------------- | ------------- |
| define | Rebuilds the pattern.   |
| attach | This 'marks' a frame and thus you know where the items have to be placed.   |

