Properties are the heart of how Forgero expands the stats and functionality of tools. Currently, only attributes are supported by the use of properties. These attributes describe bonuses to stats that should be applied to certain materials, gems, tools, etc.. Attributes and their placement was originally hardcoded by using strategies on tool part classes, but this approach was really hard to expand. In an effort to make this mod more data-driven and easier to configure, i created a system where properties are described wherever, parsed by Forgero and placed in a pool of properties which will be filtered based on a desired target(or lack thereof) when needed.

Properties are attached to another form of data, like materials: 
```
{
  "name": "Diamond",
  "rarity": 100,
  "type": "MINERAL",
  "properties": {
    "attributes": [
      {
        "type": "MINING_LEVEL",
        "order": "BASE",
        "operation": "ADDITION",
        "value": 3.0,
        "condition": {
          "target": "TOOL_PART_TYPE",
          "tag": [
            "HEAD"
          ]
        }
      },
      {
        "type": "DURABILITY",
        "order": "BASE",
        "operation": "ADDITION",
        "value": 500,
        "condition": {
          "target": "TOOL_PART_TYPE",
          "tag": [
            "HANDLE",
            "BINDING"
          ]
        }
      }
    ],
    "passive:": [],
    "active": []
  },
  "ingredient": {
    "item": "minecraft:diamond"
  },
  "palette": {
    "name": "diamond",
    "include": [
      "minecraft:textures/item/diamond_shovel.png",
      "minecraft:textures/item/diamond_pickaxe.png",
      "minecraft:textures/item/diamond_leggings.png"
    ],
    "exclude": [
      "minecraft:textures/item/iron_shovel.png",
      "minecraft:textures/item/iron_pickaxe.png"
    ]
  },
  "primary": {
    "properties": {
      "attributes": [
        {
          "type": "MINING_SPEED",
          "order": "BASE",
          "operation": "ADDITION",
          "value": 8.0,
          "condition": {
            "target": "TOOL_PART_TYPE",
            "tag": [
              "HEAD"
            ]
          }
        },
        {
          "type": "DURABILITY",
          "order": "BASE",
          "operation": "ADDITION",
          "value": 1000.0,
          "condition": {
            "target": "TOOL_PART_TYPE",
            "tag": [
              "HEAD"
            ]
          }
        },
        {
          "type": "ATTACK_DAMAGE",
          "order": "BASE",
          "operation": "ADDITION",
          "value": 3.0,
          "condition": {
            "target": "TOOL_PART_TYPE",
            "tag": [
              "HEAD"
            ]
          }
        }
      ],
      "passive:": [],
      "active": []
    }
  },
  "secondary": {
    "properties": {
      "attributes": [
        {
          "type": "MINING_SPEED",
          "order": "MIDDLE",
          "operation": "ADDITION",
          "value": 1.0,
          "condition": {
            "target": "TOOL_PART_TYPE",
            "tag": [
              "HEAD"
            ]
          }
        },
        {
          "type": "ATTACK_DAMAGE",
          "order": "MIDDLE",
          "operation": "ADDITION",
          "value": 1.0,
          "condition": {
            "target": "TOOL_PART_TYPE",
            "tag": [
              "HEAD"
            ]
          }
        },
        {
          "type": "DURABILITY",
          "order": "MIDDLE",
          "operation": "MULTIPLICATION",
          "value": 1.3,
          "condition": {
            "target": "TOOL_PART_TYPE",
            "tag": [
              "HEAD"
            ]
          }
        }
      ],
      "passive:": [],
      "active": []
    }
  }
}
```
If an attribute has no condition, it will be applied whenever the material is in used. Conditions regarding Tool part Placement is done to filter specific buffs to materials being used in effective locations. These attributes are completely customisable and can be mixed and mashed as much as you want. Gems work the exact same way. This approach to boosting stats is planned for use when I start implementing different tool part patterns as well.

The order, value and operation will determine in which order and in which way it will affect the stats of a tool. A additive attribute will add its value to the base, while a multiplicative operation will multiply the base with its value. Balancing the attributes when they can scale will be hard. Attributes are added/multiplied in order based on their "order" attribute,
