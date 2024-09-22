### Imports

To get started add the import
```
import com.ztrolix.zlibs.api.custom;
import net.minecraft.block.Block;
import net.minecraft.item.*;
import java.util.List;
```

### Custom Item Groups

To make a custom item you add `custom.ItemGroup()` to the Mod Initializer
```
List<Item> items = List.of(
        exampleBlock,
        exampleItem,
        exampleArmor,
        exampleWeapon
);
custom.ItemGroup("example_group", MOD_ID, exampleItem, items);
```

Adding a custom item to the Item Group without creating another one
```
List<Item> items = List.of(
        exampleBlock,
        exampleItem,
        exampleArmor,
        exampleWeapon
);
custom.AddToItemGroup("example_group", MOD_ID, items);
```

### Custom Blocks

To make a custom item you add `custom.Block()` to the Mod Initializer
```
Item exampleBlock = custom.Block("exampleBlock", MOD_ID, ItemGroups.TOOLS);
```

### Custom Items

To make a custom item you add `custom.Item()` to the Mod Initializer
```
Item exampleItem = custom.Item("exampleItem", MOD_ID, ItemGroups.TOOLS);
```

### Custom Weapons

To make a custom item you add `custom.Weapon()` to the Mod Initializer
```
Item exampleWeapon = custom.Weapon("exampleWeapon", MOD_ID, ItemGroups.TOOLS);
```

### Custom Armor

To make a custom item you add `custom.Armor()` to the Mod Initializer
```
Item exampleArmor = custom.Armor("exampleArmor", MOD_ID, ArmorMaterials.DIAMOND, ArmorItem.Type.BOOTS, ItemGroups.TOOLS);
```