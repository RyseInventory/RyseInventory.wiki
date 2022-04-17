_In update 1.8.0 we can expect a complete animation system! Included are e.g. Lore/Displayname animations of ItemStacks. Animation of the title in the inventory up to the "Slide Animation". Since this system is quite complex, the wiki should help with the work._


## How do I animate a name on an item?
_Before we start animating an item, we need to know how the associated builder works._

| Function  | Description | Example |
| ------------- | ------------- | ------------- |
| item  | This function is needed because we are saying that this item should be animated.   | `#item(your IntelligentItem)`
| copy  | With #copy() you can copy all animation settings from another animation. Important! The identification you can set with #identifier() will not be taken over!   | `#copy(Other animator)`