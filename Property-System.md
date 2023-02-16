# Property system
Forgero's property system makes it possible to attach properties to parts and resources that can be combined to affect a tool in many different ways. There are no limitations imposed by the system for which properties can be embedded into which resources. If a property is present on a tool or a part, Forgero will try to make it work to the best of its abilities. The authors of the Forgero packages are encouraged to follow conventions for where properties are best suited, to make content more predictable and to make it easier to maintain and support content from different packages.

## Attributes & Features
There are two types of properties to keep in mind when working with Forgero. Attributes are numerical stats that can be reduced to a single number. Typical attributes are: Attack damage, attack speed and Mining speed. The attributes are closely linked to Minecraft's own attributes, but are calculated and maintained vastly different. This is because Forgero relies on building attributes using the part relation of tools. This means that the attributes are designed to be combined with other attributes to make it possible to create interesting results when different materials, schematics and parts are combined together.

Features are additional properties you wish to attach to a resource that can't be represented by a number. This can be Vein mining, magnetism or Teleportation. These features are generally handled by specific feature handlers, and does not follow a general convention for which fields to define, as they are mostly quite different, and needs to be handled by special case handlers.

## Attributes
Attributes can be calculated individually, but often needs to be pooled together with other attributes to produce meaningful values. Earlier versions of Forgero relied on having attributes match 1:1 with Minecraft own attributes, but have changed implementations to allow attributes to be affected by other attributes. This means that calculating an Attack speed attribute, can be affected by the weight of a tool(WHEN WEIGHT IS IMPLEMENTED SOONISH), but this is dependent on the handler that calculates the attack speed attribute.

### Available attributes

#### Rarity
Attribute for keeping track the value of any given resource. Often used to decide where different components should be spawned in the world, as well as a measure of how good your part/tool is.

#### Durability | Attack damage | Mining speed | Attack damage | Mining level
Exactly the same as in Minecraft


### Attribute applications
There are several different ways we need to produce attributes, there are base stats for parts, stats applied from upgrading a part with a material, upgrading a part with another part and displaying stats that will not only be present on a resource. To give more context on this issue, take this scenario: 

Which attributes from Iron should be present when combined with a pickaxe schematic, and which attributes should be present when upgrading the same pickaxe head with iron? 

Ideally we want the attributes from combining a schematic and a material to be different from simply upgrading something with a material, as we would want something different to happen when crafting with a material and when we upgrade with a material. Forgero solves this by using different contexts for which attributes to apply in different situations.

#### Composite
```
"order": "COMPOSITE",
```
##### TLDR
Attributes with this annotation will be calculated together and transformed when passed to the next state in the line. Very useful for combining materials and schematic properties as base * multiplier into base attributes for a part.

**Material**
```
{
   "type": "MINING_SPEED",
   "order": "COMPOSITE",
   "operation": "ADDITION",
   "value": 5
}
```
**Schematic**
```
 {
    "type": "MINING_SPEED",
    "order": "COMPOSITE",
    "operation": "MULTIPLICATION",
    "value": 1.5
 }
```
**Result: MINING_SPEED -> 7.5**


Composites are elements that are composed/constructed of other elements. Being a composite means that it is entirely reliant on what it is made of to have any kind of value. Parts made from schematics and materials, as well as tools are good examples of composites, as their stats, name and properties are entirely dependent on what is is made of. Materials and schematics are not composites, as their properties/state has clearly been defined in the configuration, and they are not supposed to be able to be changed by the player. In the future, some composite materials might be introduced in extension packs.

Composites are very special in Forgero, as it is the mechanism that allows it to scale without requiring exhaustive resource implementations. You define the unique parts, and Forgero figures out how they should be combined together.

As composites usually form the base of a part, it is logical to assume that this is where the attributes with the biggest impact will be calculated. When calculating the attributes of a composite, attributes annotated with `"COMPOSITE"` will be calculated with other composite attributes and transformed. It is important to mention that there needs to be at least 2 composite attributes available for it to be calculated. They are meant to complement each other.

##### Convention
Composite attributes are normally referred to as the base attributes of parts. This normally consists of a base and a multiplier. It is normal for the material to have a base stat, and a schematic to have the multiplier. This makes it easy to scale a multiplier with better schematics, as well as keep the values for the material close to the material properties from minecraft. 

Default pickaxe head schematic:
```
{
   "type": "PICKAXE_HEAD_SCHEMATIC",
   "name": "pickaxe_head",
   "properties": {
      Attributes: [
      {
        "type": "MINING_SPEED",
        "order": "COMPOSITE",
        "operation": "MULTIPLICATION",
        "value": 1
      }
      ]
   }
}
```

Default iron material:
```
{
   "type": "METAL",
   "name": "iron",
   "properties": {
      Attributes: [
       {
        "type": "MINING_SPEED",
        "order": "COMPOSITE",
        "operation": "ADDITION",
        "value": 6
      },
      ]
   }
}
```
In this case, the iron pickaxe head which is a composite of these reosurces, would have a calculated mining speed of 6, because the scaler is only 1. The vanilla schematics normally use a scaling of 1, as this value should be the one that is the closest to the vanilla counterpart. When composite attributes have been calculated, they will be transformed to another attribute, which will be passed untouched to the top where it is needed. 

Resulting attribute:
 ```
{
   "type": "MINING_SPEED",
   "order": "BASE",
   "operation": "ADDITION",
   "category": "PASS",
   "value": 6
}
```
#### Upgrades
`"category": "OFFENSIVE"`

Upgrade attribute only applies when dealing with states that can be put into slots. Slots have a category by default, that will try to limit which types of attributes will be extracted from resources in a specific slot.

The available categories are: Offensive, Defensive and Utility.
All slots needs a category, so this field is important. When defining attributes on materials, the category specified on the attribute will decide if the attribute will be used when the material is in a slot.

In this example, 300 durability will be added to the base when the resource containing this attribute is placed in a slot with the utility category. Attributes annotated with: UTILITY, OFFENSIVE, DEFENSIVE, PASS or ALL, will be used when fetching attributes from stuff placed in upgrade slots.
```
{
   "type": "DURABILITY",
   "order": "BASE",
   "operation": "ADDITION",
   "category": "UTILITY",
   "value": 300
}
```
In some cases materials are placed into slots where they should not work very well. Using leather as reinforcement on a sword blade might be a bad idea, so the attributes should reflect this.
```
{
   "type": "ATTACK_DAMAGE",
   "order": "BASE",
   "operation": "ADDITION",
   "category": "OFFENSIVE",
   "value": -1
}
```
Sometimes you want to apply the same attribute regardless of which category the slot is. Then you can use the "ALL" category, which will apply this to all slot types.
```
{
   "type": "RARITY",
   "order": "BASE",
   "operation": "ADDITION",
   "category": "ALL",
   "value": 15
}
```
The type of the slot is the only limiting factor when it comes to what can be placed in the slot, which makes it possible to also put other parts into slots. This makes it possible to add guards to swords, place pommels into handles, and eventually, do multi-head tool heads. This complicates the attributes, as parts are generally composed of materials and schematics, as opposed to just plain attributes when using materials in slots. Because parts generally have a specific targeted use, their attributes are usually(Hopefully!) designed in a way that would make sense when applied to a slot. Pommels and guards are intended to be places into slots, so the sword guard schematic multipliers only apply stats that would make sense for a sword guard. Composite attributes are therefore given the PASS tag in to category field, to signal that the slot should apply that attribute regardless of any category the slot had. This is done automatically, so you don't need to define anything to make this work.

#### Local

Attributes defined as local attributes will only ever be evaluated on the resource it originates from. This is important when you don't want values to be up to higher components. An example of this is how rarity is defined locally on schematics to aid the loot system in deciding where these schematics should be placed.

```
{
  "type": "RARITY",
  "order": "BASE",
  "category": "LOCAL",
  "operation": "ADDITION",
  "value": 66
},
```
This will result in the rarity of a resource being 66 when queried alone, but this value will be ignored when fetching attributes for components that depend on this resource.


### Id, parents and overrides
`"id": "wood-attack-damage-composite-base"`

Because it is possible to create abstract parent-child relations in your resources, you can create templates that you wish other resources to use. This can make it easier to create baseline stats for similar types of resources, materials and schematics. Metals, stones and woods use this extensively to create similar materials with unique characteristics. To make it possible to create unique unique materials, some stats will have to be overridden by child resources. By annotating a attribute with an id, you make it possible to override this attribute by any other resource that inherit from this resource.

Abstract resources define base attributes that can be overridden like this:
```
{
   "id": "wood-attack-damage-composite-base",
   "type": "ATTACK_DAMAGE",
   "order": "COMPOSITE",
   "operation": "ADDITION",
   "value": 2.0
}
```
Overriding attributes in child resources can be done like this:
```
{
   "id": "wood-attack-damage-composite-base",
   "type": "ATTACK_DAMAGE",
   "order": "COMPOSITE",
   "operation": "ADDITION",
   "value": 4.0
}
```
This example would ensure that the original attack damage attribute with a value of 2, will be replaced by a new one with a value of 4.

Resources with a parent will inherit ALL attributes from the parent, so plenty of overrides will be needed if you want to customize resources to be completely different from their parent.

The general convention for naming id's is like this `"id": "parent_resource_name-attribute_type-category/composite"`.


### Operations
`"operation": "MULTIPLICATION | ADDITION"`

There are 2 numeric operations available in the attribute format. As expected they either multiply or add to another value. All operations are handled in a specific order, they are sorted by addition -> multiplication. This means that a chain of attributes like this:

[ADDITION, MULTIPLICATION, ADDITION, ADDITION, MULTIPLICATION]

will be calculated like this:

(ADDITION + ADDITION + ADDITION) * MULTIPLICATION * MULTIPLICATION

#### Convention
There were originally 4 available operations: ADDITION, SUBTRACTION, MULTIPLICATION and DIVISION, but it was slimmed down to make the attributes easier to write. You are therefore encouraged to use negative value with the ADDITION operator to subtract values, as well as values between 0-1 to do division.

#### Examples
Reducing the base attack speed by 10%
```
{
   "type": "ATTACK_DAMAGE",
   "order": "BASE",
   "operation": "MULTIPLICATION",
   "value": "0.90",
}
```
Adding 2 to base mining speed
```
{
   "type": "MINING_SPEED",
   "order": "BASE",
   "operation": "ADDITION",
   "value": "2",
}
```

Subtracting 2 from base mining speed
```
{
   "type": "MINING_SPEED",
   "order": "BASE",
   "operation": "ADDITION",
   "value": "-2",
}
```

### Order
`"order": "BASE"`

To give more control over how attributes will be calculated, Forgero give you the option to place attributes into different orders. This ensures that your attributes can be calculated in the way you envisions.

The available orders are: BASE, MIDDLE, END.
Each order calculates it's attributes down to a single number before moving to the next order. The most used order is the base. it is not very often needed to specify higher orders unless you want to apply an attribute in a very specific way.

#### Example
This is how attributes will be ordered and calculated:

Base: [MULTIPLICATION, ADDITION, ADDITION], MIDDLE: [MULTIPLICATION], END: [ADDITION, MULTIPLICATION]

Sorted:
Base: [ADDITION, ADDITION, MULTIPLICATION], MIDDLE: [MULTIPLICATION], END: [ADDITION, MULTIPLICATION]

Beginning calculation: ([] brackets signal the scoped attributes inside an order)
[END: ([Middle: ([Base: ((ADDITION + ADDITION) * MULTIPLICATION)] * MULTIPLICATION)] + ADDITION) * MULTIPLICATION] = RESULT

### Conditional attributes
The attribute property also have another powerful field, the condition field. Conditions are used when attributes should only be applied in special cases. These can be: interacting with blocks, entities or checking basic data available on the tool.

Conditions are composed of a target, and a set of tags. The target is the type of condition you want to check, and the tag is a list of accepted values. The currently available targets are: TYPE, ENTITY and BLOCK. 

The Type target accepts any know Forgero type, and matches it with the listed tags. When fetching all of the stats for a tool, the types of every tool, part and component will be added to a list which can be used for comparison in the condition field.
```
{
   "type": "ATTACK_SPEED",
   "order": "COMPOSITE",
   "operation": "ADDITION",
   "value": -1,
   "condition": {
      "target": "TYPE",
      "tag": [
         "HANDLE"
      ]
   }
 }
```


Conditions can also be used to target specific entities like this.

```
{
   "type": "ATTACK_DAMAGE",
   "order": "BASE",
   "operation": "ADDITION",
   "value": 5,
   "condition": {
      "target": "ENTITY",
      "tag": [
         "minecraft:pig"
      ]
   }
}
```

### Data format
This is what attribute data in converted to internally.
```
public static class Attribute {
    public int priority = 0;
    public String id = Identifiers.EMPTY_IDENTIFIER;
    public String type;
    public CalculationOrder order;
    public NumericOperation operation;
    public float value;
    public PropertyPojo.Condition condition;
    public Category category;
}
```

## Features
Features are more advanced properties and have no general rules for how to be handled. Generally they are queried at different points in the system, and managed by dedicated handlers. Examples of this are the LumaHandler, which looks for features with the "EMMISIVE" type, and uses its value to calculate the light level that should be emitted. Features are generally separated by their "TYPE" field, and then it's up to the handler to make sense of the available objects and their data. Not all features need to provide any specific data, they only needs to be present, like the "GOLDEN" feature, which prevents piglins from attacking you when present.

### Data format
Features use a general data formats with a variety of fields available for adding properties. A bigger file with lots of data available was done for ease of access and to make it easier to add new Features.

```
public static class Feature {
    public int priority = 0;
    public String id = Identifiers.EMPTY_IDENTIFIER;
    public String type;
    public String name;
    public float value;
    public int level;
    public List<String> tags;
    public BreakingDirection direction;
    public String[] pattern;
    public String description;
}
```

### Available features
There are numerous available features which are supported in Forgero. Here's a list as well as how they work. (COMING SOON TO A WIKI NEAR YOU)

#### Vein mining

#### Pattern mining

#### Magnetic

#### Emissive

#### Golden

#### Unbreakable

#### Soul reaping

#### Soul binding

#### Undying

#### Luck 
(Might be moved to attributes)

#### Effectiveness




