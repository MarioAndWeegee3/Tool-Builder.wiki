## Wood
Wood handles are made from sticks.

Wood handles, like sticks, change nothing about the tool. However, they will apply the Growing effect.
## Stone
Stone handles are made from cobblestone. 

Stone handles change the following properties:
* Increase Base Durability by 20
* Decrease final Durability to 95%
* Decrease Mining/Attack speed to 90%
* Reduce Enchantability by 10
## Gold
Gold handles are made from Gold Ingots.

Gold handles change the following properties:
* Decrease Base Durability by 10
* Increase Final Durability to 120%
* Increase Mining/Attack Speed to 118%
* Increase Enchantability by 10
## Bone
Bone handles are made from Bones.

Bone handles change the following properties:
* Increase Base Durability by 30
* Decrease Final Durability to 90%
* Increase Mining/Attack Speed to 108%
* Decrease Enchantability by 5
## Diamond
Diamond handles are made from Diamonds

Diamond handles change the following properties:
* Increase Base Durability by 35
* Increase Final Durability to 125%
* Increase Mining/Attack Speed to 120%
* Decrease Enchantability by 10

# Gripping
Handles can be gripped to increase the final tool's attack speed and mining speed.

# Bow Draw Speed

This is the method that calculates the draw speed multiplier:
```java
public float getDrawSpeedMultiplier(){
    if(speedMod > 1){
        return speedMod + 0.15f;
    } else if(speedMod < 1){
        return speedMod - 0.15f;
    } else {
        return speedMod;
    }
}
```