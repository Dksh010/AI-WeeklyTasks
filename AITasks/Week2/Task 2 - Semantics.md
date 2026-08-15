## Semantic Net for Wildlife Image Sorting

### Group Members

- Manish
    
- Suraj
    
- Arvind
    
- Ashok
    

**Person sharing the final output:** Manish

## Introduction

For this activity, our group created a semantic net that can be used to represent the relationship between animals and birds. The idea is to help a machine vision system classify wildlife images.

A **semantic net** is a way of representing knowledge using concepts and relationships. The concepts are shown as nodes, while the relationships between them are shown as links.

In our example, **Animal** is the main concept. Birds are a type of animal, but they have some features that make them different from other animals.

## Semantic Net

The basic structure of our semantic net is:

![[Pasted image 20260815121850.png]]
## Main Relationships

Our semantic net can be described using the following relationships:

|Concept|Relationship|Concept / Property|
|---|---|---|
|Bird|is a|Animal|
|Mammal|is a|Animal|
|Reptile|is a|Animal|
|Bird|has|Feathers|
|Bird|has|Wings|
|Bird|has|Beak|
|Bird|usually lays|Eggs|
|Mammal|usually has|Hair/Fur|
|Mammal|usually gives birth to|Live young|
|Reptile|usually has|Scales|
|Reptile|usually lays|Eggs|

The important relationship here is **"is a"**. If the system identifies something as a bird, it can also infer that it is an animal because:

**Bird → is a → Animal**

This is called **inheritance** in knowledge representation. A bird can inherit general properties from the Animal category while also having its own specific properties.

## Difference Between Animals and Birds

A bird is not separate from the animal category. Instead, **birds are a type of animal**.

For example:

```text
Animal
   |
   └── Bird
        ├── Feathers
        ├── Wings
        ├── Beak
        └── Usually lays eggs
```

This is useful for the machine vision project because the system can classify an image at different levels.

For example, if the machine vision system recognises feathers, wings and a beak, it may identify the image as a **bird**. Once it identifies it as a bird, it can also classify it as an **animal** because the semantic net tells the system that:

**Bird → is a → Animal**

The system could then continue further. For example:

```text
Animal
   ↓
Bird
   ↓
Eagle
```

An eagle would therefore inherit the properties of a bird and an animal.

## How This Could Help Machine Vision

The semantic net itself does not look at an image. The machine vision system would first extract information from the image, such as shapes, colours, feathers, wings or other visual features.

The semantic net can then provide the knowledge structure for interpreting those results.

For example:

**Image → detected feathers + wings + beak → Bird → Animal**

This gives the system a way to connect what it sees with concepts that it already knows.

## Conclusion

Our semantic net shows that birds are a category within the larger category of animals. It also shows the properties that are normally associated with birds, mammals and reptiles.

This type of structure can help an AI system organise information and make simple inferences. Instead of treating every animal as a completely separate concept, the system can understand that different categories are connected. This makes the knowledge easier to organise and can help the machine vision system classify wildlife images.