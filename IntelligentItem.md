With an Intelligent Item you fill the inventory. But you can also decide if the player is able to see or click on the item.

## How to create a intelligent item with a intelligent error?
_This shows the case when you do not have the permission to see._

Here you see a normal intelligent item. Only there are 2 special features. The 1 special feature is that we implement a method from an interface. Furthermore, below we have a **#canSee()** method with a BooleanSupplier.
When the player opens the inventory, it checks if the player has the permission "item.lookup" in that case.
If he does not have this permission, the item will not be shown to him and everything we wrote in the implemented method will be executed.

![](https://i.imgur.com/3kPwJul.png)

As you can see, we do not have the permission. Accordingly, the item is not displayed and the message we set is sent to us.

![](https://i.imgur.com/kZcUShG.png) ![](https://i.imgur.com/ClHmr43.png)

***

_This shows the case when you do not have the permission to click._

If he doesn't have the permission, he will be shown the item, but when he tries to click on it, everything will be executed inside our implemented method.

![](https://i.imgur.com/YTrRyUx.png)

As you can see, the item is displayed, but we do not have the permissions to click on the item.

![](https://i.imgur.com/3kl6Tw4.png) ![](https://i.imgur.com/N1hrBis.png)


## Both combined

![](https://i.imgur.com/iDQd2zR.png)