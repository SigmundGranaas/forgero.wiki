# Forgero property system
Forgero's property system makes it possible to attach properties to parts and resources that can be combined to affect a tool in many different ways. There are no limitations imposed by the system for which properties can be embedded into which resources. If a property is present on a tool or a part, Forgero will try to make it work to the best of its abilities. The authors of the Forgero packages are encouraged to follow conventions for where properties are best suited, to make content more predictable and to make it easier to maintain and support content from different packages.

## Attributes & Features
There are two types of properties to keep in mind when working with Forgero. Attributes are numerical stats that can be reduced to a single number. Typical attributes are: Attack damage, attack speed and Mining speed. The attributes are closely linked to Minecraft's own attributes, but are calculated and maintained vastly different. This is because Forgero relies on building attributes using the part relation of tools. This means that the attributes are designed to be combined with other attributes to make it possible to create interesting results when different materials, schematics and parts are combined together.

Features are additional properties you wish to attach to a resource that can't be represented by a number. This can be Vein mining, magnetism or Teleportation. These features are generally handled by specific feature handlers, and does not follow a general convention for which fields to define, as they are mostly quite different, and needs to be handled by special case handlers.

## Attributes

### Data format
