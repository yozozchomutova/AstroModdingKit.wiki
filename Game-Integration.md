List of places, where and how you can integrate your stuff into game.

# Actors
```JSON
"persistent_actors": [
    "/Game/Mods/.../YourActor"
],
```

# Lists
"item_list_entries: {"<br>
"/Game/[ path to file you want to integrate ]: {"<br>
"[ specific list in that file ]: ["<br>
"/Game/[ path to file you want to put in the list ]"<br>
```JSON
"item_list_entries": {
    "/Game/Items/ItemTypes/MasterItemList": {
        "ItemTypes": [
            "/Game/Mods/Author/MyItem_IT"
        ]
    }
}
```

## Add Item to game
```JSON
"item_list_entries": {
    "/Game/Items/ItemTypes/MasterItemList": {
        "ItemTypes": [
            "/Game/Mods/Author/MyItem_IT"
        ]
    }
}
```
alternatively you can use:
```JSON
"item_list_entries": {
    "/Game/Items/ItemTypes/BaseGameInitialKnownItemList": {
        "ItemTypes": [
            "/Game/Mods/Author/MyItem_IT"
        ]
    }
}
```

## Small T1 Printer recipe
```JSON
"item_list_entries": {
    "/Game/Components_Small/Printer_Breadboards_T1": {
        "Blueprints": [
            "/Game/Mods/Author/[ PhysicalItem ]"
        ]
    }
}
```

## Medium T2 Printer recipe
```JSON
"item_list_entries": {
    "/Game/Components_Medium/Printer_Breadboards_T2": {
        "PrinterComponent.Blueprints": [
            "/Game/Mods/Author/[ PhysicalItem ]"
        ]
    }
}
```
alternative:
```JSON
"item_list_entries": {
    "/Game/Components_Medium/Printer_Breadboards_T2_Starter": {
        "PrinterComponent.Blueprints": [
            "/Game/Mods/Author/[ PhysicalItem ]"
        ]
    }
}
```

## Large T3 Printer recipe
```JSON
"item_list_entries": {
    "/Game/Components_Large/Printer_Breadboards_T3": {
        "PrinterComponent.Blueprints": [
            "/Game/Mods/Author/[ PhysicalItem ]"
        ]
    }
}
```