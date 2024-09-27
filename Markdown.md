### Imports

To get started add the import
```
import dev.xdpxi.xdlib.api.markdown;
import net.minecraft.text.Text;
```

### Parsing

To convert markdown to Minecraft text you run
```
Text parsedText = markdown.parse("This is **bold** and *italic*");
```