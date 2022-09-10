What is pagination and why do I need it?

* Pagination is responsible for the pages. So he decides when there must be a 2 page. For the pagination to work, the user must make settings that are different for everyone.

_For pagination you also need a SlotIterator. You can find everything about the SlotIterator [here](https://github.com/Rysefoxx/RyseInventory/wiki/SlotIterator)_

## How do I get the pagination?
* Just call **InventoryContents#pagination()**. The return value is the pagination.

![](https://i.imgur.com/rOHMDwC.png)

## How can I determine how many elements there can be per page?
* Using the method **Pagination#setItemsPerPage(Integer)**. If you don't call this method, the default is 1 item per page. 

![](https://i.imgur.com/dVG57wz.png)

_For this example, 5 elements are allowed per page._

## Now how do I put elements into the pagination?
* Using the method **Pagination#setItems()**. You can pass a list or an array.

![](https://i.imgur.com/vsJtH0H.png)

_In this case we pass a list with 6 elements._

But you can also pass an **array**, or use the **Pagination#addItem** method.

![](https://i.imgur.com/B0HVQHK.png) ![](https://i.imgur.com/ANucWFf.png)

## How to create a SlotIterator for pagination?

This is what a SlotIterator can look like. With **#slot(Integer)** we tell where it should start. With the **type** we say if **vertical** or **horizontal**. Furthermore there are also **#blackList()**, **#endPosition()** and **#override()**.

![image](https://user-images.githubusercontent.com/59345967/189478238-89788b88-d8da-46b9-947d-205f3d21aa79.png)

Don't forget to assign the SlotIterator to the Pagination.


![](https://i.imgur.com/cio29DT.png)

_You need more information? Go to the SlotIterator topic or [click here](https://github.com/Rysefoxx/RyseInventory/wiki/SlotIterator)_

## Final code

![image](https://user-images.githubusercontent.com/59345967/189478429-86243f4c-0b7f-445c-a22d-a77dfd989775.png)

Furthermore, there are still functions in the pagination. Here is a table with a description.

| Function  | Description |
| ------------- | ------------- |
| copy | With the **copy()** function, you can copy the current pagination so that the original one is not changed.   |
| page | With the **page()** function you get the current page you are on.   |
| lastPage | With the **lastPage()** function you get the last possible page.   |
| inventory | With the **inventory()** function you get the current inventory.   |
| isLast | The **isLast()** function tells you whether you are on the last page (true) or not (false).   |
| isFirst | The **isFirst()** function tells you whether you are on the first page (true) or not (false).   |
| next | The **next()** function increments the current page by 1.   |
| previous | The **previous()** function decrements the current page by 1.   |
| setItems | With the function **setItems()**, items can be set that will later be placed based on the SlotIterator. An **array** or a **list** can be passed.   |
| addItem | With the function **addItem()** you pass a single item into the list, which will be displayed later in the inventory based on the SlotIterator. |
| iterator | With the function **iterator()** you pass your created SlotIterator. |
| setItemsPerPage | With this function you can determine how many elements should be displayed per page. Note! If you have specified the **endPosition** in the SlotIterator, this specification will be ignored. |