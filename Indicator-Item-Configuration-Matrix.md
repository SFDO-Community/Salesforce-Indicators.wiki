# Text Field
## Simple Setup
|Icon or Image|Empty Static Text Behavior|Zero Value Handling|Static Text|Field Value|Display Result|Status|
|---------|-----|------|-------|------|-----|-----|
|`standard:account`|`Use Field Value`|_any_||`Text`|Account Icon color with `TEX`|
|`standard:account`|`Use Field Value`|_any_||`0`|Account Icon color with `0`|Zero Value Handling only works with Number, Pct, Currency fields|
|`standard:account`|_any_|_any_|`ABC`|`Text`|Account Icon color with `ABC`|
|`standard:account`|`Use Icon Only`|_any_||`Text`|Account Icon|
|`standard:account`|_any_|_any_|_any_|[Blank]|No Icon|
|`standard:account`|_any_|_any_|`ABC`|`Text`|Account Icon color with `ABC`|
|`standard:account`|`Use Icon Only`|_any_||`Text`|Account Icon|
|`standard:account`|_any_|_any_|_any_|[Blank]|No Icon|
|`/img/samples/color_green.gif`|`Use Icon Only`|||`Text`|Green Square|Issue #91|
|`/img/samples/color_green.gif`|_any_||`ABC`|`Text`|Ghost Text|Not Recommended|
|`/img/samples/color_green.gif`|`Use Field Value`|||`Text`|Ghost Text|Not Recommended|
|`/img/samples/color_green.gif`|_any_|_any_|_any_|[Blank]|No Icon|

## Inverse Setup
`Show when False or Blank` is `true`
|Inverse Icon Value or Image|Empty Static Text Behavior|Zero Value Handling|Inverse Static Text|Field Value|Display Result|Status|
|---------|-----|------|------|-----|-----|-----|
|`standard:account`|`Use Field Value`|_any_||`Text`|Account Icon color with `TEX`|
|`standard:account`|_any_|_any_|`ABC`|`Text`|Account Icon color with `ABC`|
|`standard:account`|`Use Icon Only`|_any_||`Text`|Account Icon|
|`standard:account`|_any_|_any_||[Blank]|No Icon|
|`/img/samples/color_red.gif`|`Use Icon Only`|_any_||`Text`|Red Square|Issue #91|
|`/img/samples/color_red.gif`|_any_|_any_|`ABC`|`Text`|Ghost Text|Not Recommended|
|`/img/samples/color_red.gif`|`Use Field Value`|_any_||`Text`|Ghost Text|Not Recommended|
|`/img/samples/color_red.gif`|_any_|_any_||[Blank]|No Icon|