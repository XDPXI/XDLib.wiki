### Setup your `build.gradle`

Add the maven to your `repositories`
```
maven {
	url = "https://api.modrinth.com/maven"
	content {
		includeGroup "maven.modrinth"
	}
}
```

Once you have added that you will add the mod implementation to the `dependencies`
```
modImplementation("maven.modrinth:ztrolixlibs:${project.zlibs_version}")
```

### Add the verion of mod in `gradle.properties`

Add the mod as a dependency to `depends`
```
zlibs_version=2.0.0-Beta.18
```

### Require the mod in `fabric.mod.json`

Add the mod as a dependency to `depends`
```
"ztrolix-libs": "2.0.0-Beta.17"
```