_In update 1.2.2 we can expect a pattern system. At the beginning there will be 2 patterns. Once the ContentPattern and the SearchPattern. The pattern, which the player can define at will, will simply mirror the inventory at the end. The pattern could look like this:_

* "XXXXXXXXX",
* "XXXXXXXXX",
* "XXXXXXXXX",
* "XXXXXXXXX",
* "XXXXXXXXX",
* "XXXXXXXXX"

_You can easily see that this pattern reflects a 9x6 inventory. (There are 6 rows + in each row 9 X reflecting the columns)._

## How do I create a ContentPattern?
Creating a ContentPattern is not difficult, because the InventoryContents class already does most of this.

_Here are basic methods for now_
| Function  | Description
| ------------- | ------------- |
| define | Here we set the pattern. (Similar to the one shown above.)
| set  | With #set, you can assign an ItemStack to a single frame in the pattern. e.g. #set('X', new ItemStack(Material.CACTUS))
| getPattern  | This will give you your pattern, which you set with #define.

### _Possible example:_
| Example  | Ingame |
| ------------- | ------------- |
| ![image](https://user-images.githubusercontent.com/59345967/173229716-2c48bfe3-a56a-4a99-85c8-da036a821a43.png)   | ![image](https://user-images.githubusercontent.com/59345967/173229760-e912e8b4-8fda-40e8-87a9-6e3a4e1b8d37.png)

 * As you can see, I used #define to set my pattern.
 * The frame O reflects the material STONE.
 * The frame X reflects the material BARRIER.
 * As a result, we have a T mapped in our inventory. This T is surrounded by barriers.

## How do I create a SearchPattern?
Also in the SearchPattern, the InventoryContents class does most of the work.

_Here are basic methods for now_
| Function  | Description
| ------------- | ------------- |
| define | Here we set the pattern. (Similar to the one shown above.)
| searchForIntelligentItems  | Using this method, all IntelligentItems can be found based on a frame.
| searchForItemStacks  | Using this method, all ItemStacks can be found based on a frame.
| getPattern  | This will give you your pattern, which you set with #define.

### _Possible example:_
| Example  | Ingame |
| ------------- | ------------- |
| ![image](https://user-images.githubusercontent.com/59345967/173230308-f34ec651-aada-46fa-9e1c-f5f5e0be3475.png) | ![image](https://user-images.githubusercontent.com/59345967/173230192-79c6dd04-af05-4294-8603-d17186eec892.png) ![image](https://user-images.githubusercontent.com/59345967/173230293-35011497-937b-4d4a-8098-48c12a549b4a.png)

 * As you can see, I used #define to set my pattern.
 * The frame O reflects the material BEDROCK.
 * The frame X reflects the material BARRIER.
 * The frame Y reflects nothing.
 * As a result, we have a O mapped in our inventory.