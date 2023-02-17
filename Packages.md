Packages is the primary way of adding new content to Forgero. Packages provide the data for the actual content, and organizes it a way that is easy to manage.

## Requirements
Packages needs to be placed in the `data/forgero/packs` folder. The content is placed inside a folder with the name of your pack. The actual name of the folder is not important, but it is highly recommended to name the folder the name of the pack. 

To be registered as a package, there needs to be a package.json file in the root folder of the package.

Example:
```
{
  "name": "forgero-extended",
  "resource_type": "PACKAGE",
  "priority": 4,
  "namespace": "forgero",
  "dependencies": [
    "minecraft",
    "forgero",
    "forgero-vanilla"
  ]
}
```

### The Mod requirement
