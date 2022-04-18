_In update 1.8.0 we can expect a complete animation system! Included are e.g. Lore/Displayname animations of ItemStacks. Animation of the title in the inventory up to the "Slide Animation". Since this system is quite complex, the wiki should help with the work._

_This help page follows a chronological order. Please start at the top._

## How do I create an IntelligentItemColor?
_With the IntelligentItemColor you can easily create a color. Supported are the most common uses such as Hex, Bukkit ChatColor, Bungee ChatColor, RGB and Paragraph._
_Enclosed is a small table of possible additions._

| Function  | Description
| ------------- | ------------- |
| bold  | Ensures that the frame is bold.
| strikeThrough  | Makes sure that the frame is crossed out.
| underline  | Makes sure that the frame is underlined.
| italic  | Makes the frame italic.
| obfuscate  | Ensures that the frame is obfsucated.

_Now follow possible code snippets to create a color._

| Description  | Example |
| ------------- | ------------- |
| Here you can see a builder with the ChatColor.AQUA from Bukkit  | ![idea64_ll8JnFXwpX](https://user-images.githubusercontent.com/59345967/163731104-d35ded68-3cb4-43b4-8216-0ab1d5435696.png)
| Here you can see a builder with the ChatColor.DARK_AQUA from Bungee, which is also bold and crossed out  | ![idea64_nhQgOSTLeZ](https://user-images.githubusercontent.com/59345967/163731136-c1a14772-dd79-4587-9b75-1ef01c78e2be.png)
| Here you can see a builder with the hex value #FF0003 which is also underlined.  | ![idea64_CLBg6Q25Rk](https://user-images.githubusercontent.com/59345967/163731238-d6c09385-f17f-47b4-bbdd-baf38e858fd7.png)
| Here you can see a builder with RGB values.  | ![idea64_jRHzT3Nw9w](https://user-images.githubusercontent.com/59345967/163731270-b6bc5705-a499-4795-9fe8-a7987dab498f.png)
| Here you can see a builder with a paragraph transfer. On top of that, the corresponding text is also obfuscated.  | ![idea64_Y6q0EOnVdO](https://user-images.githubusercontent.com/59345967/163731328-c943d8b0-04c0-4d19-aa27-3658a4dcfd58.png)
| Last but not least, a builder with a char handover is also possible.  | ![idea64_vaEk4Rqe1H](https://user-images.githubusercontent.com/59345967/163731353-97a831a4-08a2-454f-9451-63fd7a2e3404.png)

## How do I animate a name on an item?
_Before we start animating an item, we need to know how the associated builder works._

| Function  | Description | Example |
| ------------- | ------------- | ------------- |
| item  | This function is needed because we are saying that this item should be animated.   | `#item(your IntelligentItem)`
| copy  | With #copy() you can copy all animation settings from another animation. Important! The identification you can set with #identifier() will not be taken over!   | `#copy(Other animator)`
| loop  | With loop we say that the animation should run infinitely until the inventory is closed.   | `#loop()`
| type  | With the type we say what it is for animation. For example, there is FLASH. There the whole name is animated.   | `#type(IntelligentItemAnimatorTyp)`
| slot  | This tells us in which slot the animation should take place.   | `#slot(3)`
| color  | With #color we can assign a color to a single char like A.   | `#color('A', IntelligentItemColor.builder().bukkitColor(ChatColor.AQUA).build())`
| delay  | With #delay we can define after which time period (after the inventory was opened) the animation should start. In the example we see a delay of 3 seconds.   | `#delay(3, TimeSetting.SECONDS)`
| period  | With #period we can set the period. For example, we can specify 1 second and the item will be animated every second.   | `#period(1, TimeSetting.SECONDS)`

### _Possible example:_
| Example  | Ingame |
| ------------- | ------------- |
| ![idea64_WlJEWOkDfB](https://user-images.githubusercontent.com/59345967/163731623-141ea755-63f7-4af8-af71-b06fc736d85e.png)   | ![FLASH_EXAMPLE](https://user-images.githubusercontent.com/59345967/163731702-afd78b71-cd22-406b-a426-437c7ad0231f.gif)

 * As you can see, I still used #frame. You used the #color or #colors method to assign a color to the character before using #frame. Now we say in #frame the sequence of colors.
 * I have created the frame "ABCD". As a result, the name starts with AQUA then GOLD -> DARK_RED -> RED and then AQUA again.
 * After that I called #animate to make the animation start.
 * This realizes a possible result for the animation style FLASH. So there is still WORD_BY_WORD, where every single word is animated. Then there is FULL_WORD, where the display name is not invisible but changes color from left to right.
 * By calling the #loop() method, the animation runs infinitely. If the #loop() method is not called, the frame is run through and at the end the animation is stopped.

## How do I animate a title?
_**Note that animating the title only works with an ENDER_CHEST, CHEST, DROPPER or DISPENSER**_

_The way it works is the same as when you want to animate a name. The difference is that you don't have to specify an #item and #slot._

### _Possible example:_
| Example  | Ingame |
| ------------- | ------------- |
| ![idea64_2CiLtAjsKG](https://user-images.githubusercontent.com/59345967/163732639-54d74ea8-f07a-40b3-b945-1fcaf7ecc4b7.png) | ![WORD_BY_WORD_EXAMPLE](https://user-images.githubusercontent.com/59345967/163732623-7ed258a7-248e-47a5-91f5-dbea9c864d5d.gif)

 * In the title Animator, I decided to use the WORD_BY_WORD animation style this time.
 * As you can see, the words come in animated from left to right, and with the color we wanted.

## How do I animate a lore?
_Animating a Lore has the same structure, yet there are small differences between the other two animations._

 * And there is no #frame method in the Lore animation but #lore.
 * We pass the lore index in each case. Like e.g. 0 for 1 line in the lore. After that we pass the frame like in the other animations.
 * As a result, we can design each line the way we want it.

### _Possible example:_
| Example  | Ingame |
| ------------- | ------------- |
| ![idea64_IyHqHMqQyG](https://user-images.githubusercontent.com/59345967/163732950-f933bf77-5e08-413a-a3ec-a8022261fb73.png) | ![full_word](https://user-images.githubusercontent.com/59345967/163733032-68dbbd0f-0edf-491c-93cd-b0efac9b7573.gif)

 * In the title Animator, I decided to use the FULL_WORD animation style this time.
 * As we can see, we can see the complete lore. But the lore changes from left to right.

## How to make an inventory slide animation?
_Before we create a slide animation, we need to see what method is available._

| Function  | Description | Example |
| ------------- | ------------- | ------------- |
| from  | With #from we define the starting point of the associated item.   | `#from(0)`
| to  | With #from we define the endpoint of the associated item.   | `#to(7)`
| item  | With #item we tell which item should be animated starting at 0 up to slot 7.   | `#item(IntelligentItem.empty(new ItemStack(Material.GRANITE))`
| direction  | With #direction we say the animation style. There is every possibility, from horizontal left to right or from right to left. Vertical and diagonal.   | `#direction(AnimatorDirection.HORIZONTAL_RIGHT_LEFT)`
| delay  | With delay we specify the delay until the animation should start. If we want to wait 5 seconds before the animation starts, we can pass the following:   | `#delay(5, TimeSetting.SECONDS)`
| period  | With period we can adjust the speed. If we pass #period(1, TimeSetting.SECONDS), the item will be animated every second.   | `#period(1, TimeSetting.SECONDS)`
| blockClickEvent  | With #blockClickEvent we prevent clicking on items during the animation.   | `#blockClickEvent()`
| copy  | With #copy we can copy an already existing animation. Attention! If the animation contains a unique identification, it will not be copied..   | `#copy(Other SlideAnimation)`

### _Possible example:_
| Example  | Ingame |
| ------------- | ------------- |
| ![idea64_s8DzXv9vyK](https://user-images.githubusercontent.com/59345967/163846408-722fadd6-d997-42a7-89e2-59e85a98de5b.png) | ![SLIDE](https://user-images.githubusercontent.com/59345967/163846538-7d1dce94-254d-469d-91e2-46ac8bc87279.gif)

 * The slide animation is created with #animation() in the RyseInventory Builder.
 * In the provider you implement the init method with the SlideAnimation. Then you execute the animation.