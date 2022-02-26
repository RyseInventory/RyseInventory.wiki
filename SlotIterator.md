_A SlotIterator is only used in conjunction with a Pagination._

But what does a simple SlotIterator look like and what functions do and what are needed?

## How to create a standard SlotIterator?

The standard SlotIterator always has this structure. The used methods need every SlotIterator.
_Apart from #slot(Integer) you can also use #slot(row, column)._

* **SlotIterator.builder()** is needed to call the builder.
* With **#slot(Integer)** you specify where the SlotIterator should start to put the elements in the pagination list into the inventory.
* With **#type(SlotIteratorType)** you simply specify whether the items should be set vertically or horizontally.
* Finally **#build()** to go from the builder to the SlotIterator.

_Don't forget to put the SlotIterator into pagination! More about this in the section Pagination. For more info [click here](https://github.com/Rysefoxx/RyseInventory/wiki/Pagination)_

_That's all! The standard SlotIterator is now ready :)_

![](https://i.imgur.com/q7dVpJb.png)

## How to create a more "advanced" SlotIterator?
_This is an advanced SlotIterator. It doesn't look that advanced, does it?_

We have the structure of the standard SlotIterator. Only here we have optional functions in it.

* With **blacklist()** we simply tell it to skip these slots. No item will be placed there. We can pass a whole list as in the example or a single slot with **#addBlackList(Integer)**.
* Watch out! We have now used the **#endPosition()** function. If you told your pagination before how many elements per page are allowed, this specification doesn't count from now on.
* The elements from start to end are set per page. If you have 7 items in the list and start from 10 to 15, there will be 5 items on the 1 page, regardless if you did **#setItemsPerPage(3)**.
* When the SlotIterator has reached the end position, it starts again from the beginning until the end on the next page. It does this until all elements have been placed.

![](https://i.imgur.com/7V6Q5Fp.png)

_Here is again a table with all functions for a good overview._

| Function  | Description |
| ------------- | ------------- |
| slot | This specifies where the SlotIterator should start placing elements.   |
| blackList | This is used to specify the places where no elements may be placed.   |
| addBlackList | The same as blackList only that here a single slot is passed.  |
| endPosition | Specifies how far the SlotIterator should go. If this function is used, the **Pagination#setItemsPerPage()** specification is ignored.  |
| type | Specifies how the elements should be placed. Either horizontally from left to right or vertically from top to bottom.  |
