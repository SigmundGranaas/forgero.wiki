Conditions are small, named properties that can be applied to many different types of components. 

## Built in conditions
Conditions are used to apply conditions to tools when something happens to them, like if a soul is bound to a tool, it will become unbreakable. Tools that are unbreakable and run out of durability will become unusable, which is a conditions that signals that all functional attributes from this tool should be reduced to the minimum value. When repaired, the unusable condition will be removed, and the tool will work as expected again.

## Loot conditions
The most common use for conditions is for applying unique bonuses to loot found in different chests. These conditions are completely data driven and can be extended via data-packs. There are currently 17 registered conditions, which provide a variety of bonuses and features that affects the attribute of different components. Loot conditions have a specified chance of being applied, a target for which components it can be applied to, as well as a name which will be displayed if a resource has this condition.


Loot conditions are placed in the location data/forgero/conditions/condition_name.json

### Loot conditions data format
Data format:
```
{
  "id": "forgero:protective",
  "priority": 5,
  "target": {
    "types": [
      "SWORD_GUARD",
      "SWORD_GUARD_SCHEMATIC"
    ],
    "ids": [],
    "incompatibilities": [
    ]
  },
  "chance": 0.06,
  "properties": {
    "attributes": [
      {
        "type": "ARMOR",
        "order": "BASE",
        "operation": "ADDITION",
        "value": 3
      },
      {
        "type": "RARITY",
        "order": "BASE",
        "operation": "ADDITION",
        "value": 10
      }
    ],
    "features": [
    ]
  }
}
```