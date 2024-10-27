### Setup your `build.gradle`

Add the maven to your `repositories`
```
maven { url "https://api.modrinth.com/maven" }
```

Once you have added that you will add the mod implementation to the `dependencies`
```
modImplementation("maven.modrinth:xdlib:${project.xdlib_version}")
```

### Add the verion of mod in `gradle.properties`

Add the mod as a dependency to `depends`
```
xdlib_version=2.4.0
```

### Require the mod in `fabric.mod.json`

Add the mod as a dependency to `depends`
```
"xdlib": ">=2.4.0"
```

Add the mod in `custom`
```
"custom": {
  "xdlib": {
    "modrinthID": "id",
    "type": "release",
    "badges": [
      {
        "name": "Badge",
        "fillColor": -16172759,
        "outlineColor": -15698860
      }
    ]
  }
}
```
> `modrinthID` is your URL ID or project ID

> for `type` you can choose `release`, `beta` or `alpha`

> you can use https://argb-int-calculator.netlify.app/ for the `fillColor` and `outlineColor`