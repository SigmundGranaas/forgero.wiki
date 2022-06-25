
## Data resources 
Forgero is completely data driven. This means that all content provided by forgero is completely customizable through configuration files. The core Forgero system works as an engine for parsing data files and creating content based on these files.

A major goal for the project is to detach the Forgero core with the included data files, to make it easier for users to provide their own implementation of the forgero resource pack.

All resources share some common attributes and functionality. These attributes are:
##### name
The name of a resource is unique for its type, and is used as an identifier for this resource. Resources with the same name will be handled according to their priority. Required.

```"name": "Acacia",```

##### Dependencies
Dependencies is a list of mod Id's required for this resource to be loaded. If this requirement is not satisfied during the build of this resource, it will be discarded. This property defaults to Minecraft and Forgero. Optional.

```"dependencies": [
    "mythicmetals"
  ],```

##### parent
All resources can form parent/child relationships. This allows resources to inherit all resources from others, and override them where necessary. This makes it possible to create much smaller resource files by delegating a lot of the required properties to the parent file.  Default to nothing.

```{
  "name": "binding",
  "parent": "root_binding",
  "unique": true
}```

##### Resource type
All resources can also annotate their own types. Not necessary right now, but might be useful if resources are bundled in the same folder.

```"resource_type": "SCHEMATIC",```


##### Abstract resource
If a resource is created to only be used as a parent, and not create a independent resource, this attribute must be set to true. Defaults to false.

```"abstract_resource": true,```

##### Properties
All data resources are designed to carry unique properties. Which allows all resources to include properties at the root of the resource files. Default to nothing. 

```"properties": {
    "passive:": [],
    "active": [],
    "attributes": [
      {
        "type": "ATTACK_DAMAGE",
        "order": "BASE",
        "operation": "ADDITION",
        "value": 2.0
      },
      {
        "type": "ATTACK_SPEED",
        "order": "BASE",
        "operation": "SUBTRACTION",
        "value": 2.0
      }
    ]
  }```

To see documentation regarding properties see: [Properties](https://github.com/SigmundGranaas/forgero/wiki/Properties)

### schematics
Schematics are blueprints for different types of tool part with different and unique properties. Schematics provide the core stats, functionality and outline of different tool parts. Schematics were introduced as a way of managing possible conflicts with recipes to create tool parts, but has also evolved to become a core part of exploration and progression as more advanced schematics creates the foundation for creating new, better tools.

Directory: data/forgero/schematics 

Schematics have unique properties to help them better describe unique tool parts. 

##### type
Refers to the tool part type. Can either be head, binding or handle. Required.
```"type": "HEAD",```

##### Head type
If the type is head, it also needs to describe which head type it is. Can either be pickaxe, hoe, shovel, sword or axe.
Required if type is head.
```"toolType": "SWORD",```


##### Material count
Sets how many of a resource is required to create a tool part from a schematic. Default to 1.
```"materialCount": 2,```

##### Models
The model property specifies an array of which models the tool part should use. To reduce the amount of textures having to be maintained, schematics can refer to individual textures and reuse them across schematics. Each model object contains an Id, and a texture for every model type. Primary, secondary, and gem. Toolparts that are used for multiple types of tools, have very big models attribute, as different models apply to different scenarios. Head schematics has a slim model attribute. Required.

Template textures are stored under assets/forgero/templates/textures

knife:
```"models": [
    {
      "id": "DEFAULT",
      "model": {
        "primary": "knifehead_primary",
        "secondary": "knifehead_secondary",
        "gem": "knifehead_gem"
      }
    }
  ],```

Binding:

```"models": [
    {
      "id": "DEFAULT",
      "model": {
        "primary": "binding_primary",
        "secondary": "binding_secondary",
        "gem": "binding_gem"
      }
    },
    {
      "id": "PICKAXE_BINDING",
      "model": {
        "primary": "pickaxe_binding_primary",
        "secondary": "pickaxe_binding_secondary",
        "gem": "pickaxe_binding_gem"
      }
    },
    {
      "id": "SHOVEL_BINDING",
      "model": {
        "primary": "shovel_binding_primary",
        "secondary": "shovel_binding_secondary",
        "gem": "shovel_binding_gem"
      }
    },
    {
      "id": "SWORD_BINDING",
      "model": {
        "primary": "sword_binding_primary",
        "secondary": "sword_binding_secondary",
        "gem": "sword_binding_gem"
      }
    },
    {
      "id": "AXE_BINDING",
      "model": {
        "primary": "axe_binding_primary",
        "secondary": "axe_binding_secondary",
        "gem": "axe_binding_gem"
      }
    },
    {
      "id": "HOE_BINDING",
      "model": {
        "primary": "hoe_binding_primary",
        "secondary": "hoe_binding_secondary",
        "gem": "hoe_binding_gem"
      }
    }
  ],```

### materials 
Materials provide a lot of the primary stats of a tool, like mining speed, rarity and durability as well as which colours should be used to create the tool. There are two types of materials, primary and secondary. Materials are the primary ingredient when creating tool parts.

Directory: data/forgero/materials

Material unique properties:
##### Type
Each materials has a type. This can be wooden, stone, metal and gem. This property might affect how this affect how tool parts are handled. Required.

`"type": "WOOD",`

##### Palette
To create textures, the modeling system uses existing textures to create a colour palette used for creating new textures. If there exists a textures with the colours you want for the material, you can specify it here. The include array defines textures which should be added to the palette, and the subtract attribute lists contains textures with colours you would like to subtract from the final palette. Required.

Premade palettes are stored under assets/forgero/templates/materials

```"palette": {
    "name": "acacia",
    "include": [
      "minecraft:textures/item/acacia_boat.png"
    ],
    "exclude": [
      "minecraft:textures/item/oak_boat.png"
    ]
  },```

##### Ingredient
The ingredient property describes which item/tag should be used when crafting tool parts with this materials. Also used as the repair ingredient. Required.

```"ingredient": {
    "item": "minecraft:acacia_planks"
  },```

#### primary materials
Primary materials provide the bulk stats for a tool part, as well as the primary cost of creating the tool part. 

The primary material attribute only has a property attribute which describes properties which should only be applied when this material is applied as a primary material

```"primary": {
    "properties": {
      "attributes": [
        {
          "type": "MINING_SPEED",
          "order": "BASE",
          "operation": "ADDITION",
          "value": 2.0,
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
          "value": 59.0,
          "condition": {
            "target": "TOOL_PART_TYPE",
            "tag": [
              "HEAD"
            ]
          }
        },
        {
          "type": "MINING_SPEED",
          "order": "BASE",
          "operation": "ADDITION",
          "value": 2.0,
          "condition": {
            "target": "TOOL_PART_TYPE",
            "tag": [
              "HANDLE"
            ]
          }
        },
        {
          "type": "ATTACK_SPEED",
          "order": "BASE",
          "operation": "ADDITION",
          "value": 0.5,
          "condition": {
            "target": "TOOL_PART_TYPE",
            "tag": [
              "HANDLE"
            ]
          }
        }
      ],
      "passive": [],
      "active": []
    }
  },```

#### secondary materials 
The secondary material attribute only has a property attribute which describes properties which should only be applied when this material is applied as a secondary material

```"secondary": {
    "properties": {
      "attributes": [
        {
          "type": "MINING_SPEED",
          "order": "MIDDLE",
          "operation": "ADDITION",
          "value": 0.2
        },
        {
          "type": "ATTACK_DAMAGE",
          "order": "MIDDLE",
          "operation": "ADDITION",
          "value": 0.2
        },
        {
          "type": "ATTACK_SPEED",
          "order": "MIDDLE",
          "operation": "ADDITION",
          "value": 0.1
        }
      ],
      "passive": [],
      "active": []
    }
  }```

### Gems
Gems are a unique way of upgrading tools beyond their initial creation. Gems are designed to be levelable by combining gems of the same level in the smithing table. Gems hold unique properties which will be multiplied by their level. This means that each time a gem is leveled it's properties are made stronger.

Gems are subject to change as they are the focus of the 0.10 update.

Gems have a few unique attributes:

##### palette
Same as materials, but chooses the palette for how gems will look when applied to a tool.

```"palette": {
    "name": "stone",
    "include": [
      "minecraft:textures/block/diamond_block.png"
    ],
    "exclude": [
    ]
  },```

##### placement
An array of Tool part types, which describe where a gem can be applied.

```"placement": [
    "HEAD",
    "BINDING"
  ],```

### Tool parts
Coming...

### Tools
Coming...