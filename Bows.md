# String Materials
Bows can be crafted with different string than vanilla.

## String
Vanilla string; leaves bow unchanged

## Blaze
Uses Blaze String. Arrows will be set on fire.

# Handles
The Handle used affects the properties of the Bow.

Draw speed is calculated by this:

```java
float speedMod = handle.getDrawSpeedMultiplier();
speedMod -= 1;

if(speedMod != 0){
   speedMod = 1-speedMod;
}else{
   speedMod = 1;
}

if(grip) speedMod += 0.2;

return speedMod;
```
Then the `speedMod` is multiplied by 20 to get the final draw speed.