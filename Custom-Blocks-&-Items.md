### Imports

To get started add the import
```
import com.ztrolix.zlibs.api.custom;
import net.minecraft.block.Block;
import net.minecraft.item.*;
```

### Custom Item Groups

To make a custom item you add `custom.ItemGroup()` to the Mod Initializer
```
custom.ItemGroup("example_group", MOD_ID, exampleItem);
```

### Custom Blocks

To make a custom item you add `custom.Block()` to the Mod Initializer
```
Block exampleBlock = custom.Block("exampleBlock", MOD_ID, ItemGroups.TOOLS);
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
Item exampleArmor = custom.Armor("exampleArmor", MOD_ID, ItemGroups.TOOLS);
```