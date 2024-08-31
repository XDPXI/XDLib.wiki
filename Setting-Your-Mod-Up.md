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
modImplementation("maven.modrinth:sodium:${project.sodium_version}")
```

### Require the mod in `fabric.mod.json`

Add the mod as a dependency to `depends`
```
"ztrolix-libs": "*"
```