## Simple Setup
|Icon|Image|Empty Static Text Behavior|Static Text|Field Value|Display Result|Status|
|----|-----|-----|------|------|-----|-----|
|`standard:account`||`Use Field Value`||`Text`|Account Icon color with `TEX`|
|`standard:account`||_any_|`ABC`|`Text`|Account Icon color with `ABC`|
|`standard:account`||`Use Icon Only`||`Text`|Account Icon|
|`standard:account`||||[Blank]|No Icon|
||`/img/samples/color_red.gif`|`Use Icon Only`||`Text`|Red Square|Issue #91|
||`/img/samples/color_red.gif`|_any_|`ABC`|`Text`|Ghost Text|Not Recommended|
||`/img/samples/color_red.gif`|`Use Field Value`||`Text`|Ghost Text|Not Recommended|
||`/img/samples/color_red.gif`|||[Blank]|No Icon|

## Inverse Setup
`Show when False or Blank` is `true`
|Inverse Icon Value|Inverse Image|Empty Static Text Behavior|Zero Value Handling|Inverse Static Text|Field Value|Display Result|Status|
|----|-----|-----|------|------|-----|-----|-----|
|`standard:account`||`Use Field Value`|||`Text`|Account Icon color with `TEX`|
|`standard:account`||_any_||`ABC`|`Text`|Account Icon color with `ABC`|
|`standard:account`||`Use Icon Only`|||`Text`|Account Icon|
|`standard:account`|||||[Blank]|No Icon|
||`/img/samples/color_red.gif`|`Use Icon Only`|||`Text`|Red Square|Issue #91|
||`/img/samples/color_red.gif`|_any_||`ABC`|`Text`|Ghost Text|Not Recommended|
||`/img/samples/color_red.gif`|`Use Field Value`|||`Text`|Ghost Text|Not Recommended|
||`/img/samples/color_red.gif`||||[Blank]|No Icon|