## Dynamic Clothing System for Game Characters

### Group Members

- Manish
    
- Suraj
    
- Arvind
    
- Ashok


**Person sharing the final output:** Manish

## Introduction

For this activity, our group created a simple AI-based clothing system for a character in an action game. The game world is based on our own ecosystem, so the character can move through different environments and experience different seasons.

The idea is that the character's clothing should change automatically depending on the environment. We used **IF–THEN rules** to represent the relationship between the conditions of the environment and the clothing selected by the system.

The main inputs are:

- **Season**
    
- **Location**
    
- **Temperature**
    
- **Weather**
    

The output is the **clothing selected for the character**.

---

## Clothing Frame

### Frame: CHARACTER_CLOTHING

**Slots / Attributes:**

|Attribute|Possible Values|
|---|---|
|Season|Spring, Summer, Autumn, Winter|
|Location|City, Beach, Desert, Forest, Mountains|
|Temperature|Hot, Warm, Cool, Cold|
|Weather|Clear, Rainy, Snowy|
|Upper Body|T-shirt, Shirt, Sweater, Jacket, Thick Coat|
|Lower Body|Shorts, Trousers, Waterproof Trousers|
|Footwear|Sandals, Shoes, Boots|
|Accessories|Hat, Sunglasses, Gloves, Woollen Hat|

The system checks the environmental information and then uses the appropriate IF–THEN rule.

---

## IF–THEN Rules

### Winter

**IF** Season = Winter **AND** Location = Mountains  
**THEN** Upper Body = Thick Coat, Lower Body = Trousers, Footwear = Boots, Accessories = Gloves + Woollen Hat.

**IF** Season = Winter **AND** Location = City  
**THEN** Upper Body = Jacket, Lower Body = Trousers, Footwear = Shoes.

**IF** Season = Winter **AND** Weather = Snowy  
**THEN** Upper Body = Thick Coat, Footwear = Boots, Accessories = Gloves + Woollen Hat.

### Summer

**IF** Season = Summer **AND** Location = Desert  
**THEN** Upper Body = Light Shirt, Lower Body = Loose Trousers, Footwear = Shoes, Accessories = Hat + Sunglasses.

**IF** Season = Summer **AND** Location = Beach  
**THEN** Upper Body = T-shirt, Lower Body = Shorts, Footwear = Sandals, Accessories = Sunglasses.

**IF** Season = Summer **AND** Temperature = Hot  
**THEN** Upper Body = Light Shirt or T-shirt, Lower Body = Shorts or Light Trousers.

### Spring

**IF** Season = Spring **AND** Location = Forest  
**THEN** Upper Body = Light Jacket, Lower Body = Trousers, Footwear = Hiking Shoes.

**IF** Season = Spring **AND** Location = City  
**THEN** Upper Body = Shirt or Light Jacket, Lower Body = Trousers, Footwear = Shoes.

### Autumn

**IF** Season = Autumn **AND** Location = Mountains  
**THEN** Upper Body = Warm Jacket, Lower Body = Trousers, Footwear = Boots.

**IF** Season = Autumn **AND** Location = City  
**THEN** Upper Body = Sweater or Jacket, Lower Body = Trousers, Footwear = Shoes.

### Weather-Based Rules

The system can also use weather as an additional condition instead of relying only on season and location.

**IF** Weather = Rainy  
**THEN** Upper Body = Waterproof Jacket, Footwear = Waterproof Boots.

**IF** Weather = Snowy  
**THEN** Upper Body = Thick Coat, Footwear = Boots, Accessories = Gloves + Woollen Hat.

**IF** Weather = Clear **AND** Temperature = Hot  
**THEN** use lightweight clothing and add Sunglasses.

---

## Example of the Inference Process

Suppose the character is currently in the mountains.

The game provides the system with:

**Season = Winter**  
**Location = Mountains**  
**Temperature = Cold**  
**Weather = Snowy**

The system compares these values with its rules.

It finds:

**IF Season = Winter AND Location = Mountains  
THEN Thick Coat + Trousers + Boots + Gloves + Woollen Hat**

It can also find the rule:

**IF Weather = Snowy  
THEN Thick Coat + Boots + Gloves + Woollen Hat**

The system can combine these results and select the clothing that satisfies the conditions. This is an example of **rule-based inference**, where the system uses known facts about the environment to reach a decision.

If the character later moves to a beach during summer, the environmental values change:

**Season = Summer**  
**Location = Beach**  
**Temperature = Hot**  
**Weather = Clear**

The system then applies a different rule:

**IF Season = Summer AND Location = Beach  
THEN T-shirt + Shorts + Sandals + Sunglasses**

The character's clothing can therefore change automatically as the game environment changes.

---

## Default Rule

There can also be situations where none of the specific rules match. In that case, the system should have a **default rule** instead of leaving the character without clothing.

**IF** no specific clothing rule matches  
**THEN** use normal Shirt + Trousers + Shoes.

This gives the system a basic fallback option.

## Conclusion

Our group used an IF–THEN frame to show how an AI system could make decisions about a character's clothing. The system takes information about the character's environment as input and uses rules to decide what clothing should be used.

The basic system only considers season, location, temperature and weather, but more rules could be added later. For example, the system could consider whether the character is indoors or outdoors, whether they are fighting, swimming or travelling, or whether certain clothing is already in the character's inventory.

This shows how simple relationships between conditions can be used to create a more dynamic game world without manually changing the character's clothes every time the environment changes.