# Forgero property system
Forgero's property system makes it possible to attach properties to parts and resources that can be combined to affect a tool in many different ways. There are no limitations imposed by the system for which properties can be embedded into which resources. If a property is present on a tool or a part, Forgero will try to make it work to the best of its abilities. The authors of the Forgero packages are encouraged to follow conventions for where properties are best suited, to make content more predictable and to make it easier to maintain and support content from different packages.

## Attributes & Features
There are two types of properties to keep in mind when working with Forgero. Attributes are numerical stats that can be reduced to a single number. Typical attributes are: Attack damage, attack speed and Mining speed. The attributes are closely linked to Minecraft's own attributes, but are calculated and maintained vastly different. This is because Forgero relies on building attributes using the part relation of tools. This means that the attributes are designed to be combined with other attributes to make it possible to create interesting results when different materials, schematics and parts are combined together.

Features are additional properties you wish to attach to a resource that can't be represented by a number. This can be Vein mining, magnetism or Teleportation. These features are generally handled by specific feature handlers, and does not follow a general convention for which fields to define, as they are mostly quite different, and needs to be handled by special case handlers.

## Attributes
Attributes can be calculated individually, but often needs to be pooled together with other attributes to produce meaningful values. Earlier versions of Forgero relied on having attributes match 1:1 with Minecraft own attributes, but have changed implementations to allow attributes to be affected by other attributes. This means that calculating an Attack speed attribute, can be affected by the weight of a tool(WHEN WEIGHT IS IMPLEMENTED SOONISH), but this is dependent on the handler that calculates the attack speed attribute.

### Attribute applications
There are several different ways we need to produce attributes, there are base stats for parts, stats applied from upgrading a part with a material, upgrading a part with another part and displaying stats that will not only be present on a resource. To give more context on this issue, take this scenario: 

Which attributes from Iron should be present when combined with a pickaxe schematic, and which attributes should be present when upgrading the same pickaxe head with iron?

### Categories

### Operations

### Special case target

### Data format



## Features

### Data format
