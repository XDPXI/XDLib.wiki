### Markdown Parsing

#### Client

To get started add the import
```
import dev.xdpxi.xdlib.api.markdown;
import net.minecraft.text.Text;
```

To convert markdown to Minecraft text you run
```
Text parsedText = markdown.parse("This is **bold** and *italic*");
```