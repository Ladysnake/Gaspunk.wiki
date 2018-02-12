Welcome to the Gaspunk wiki!
This wiki contains mostly information for developers. Gameplay documentation should be available soon-ish on the FTB wiki.

---

## Installing Gaspunk in your workspace

As Ladysnake does not currently have its own maven, you have basically 3 options. Note that [very basic integration](https://github.com/Ladysnake/Gaspunk/wiki/Custom-gas-behaviour-for-your-entities) doesn't require gaspunk to be installed.

* Manually put the downloaded jar file from curse into a `lib` folder in your workspace. This is the easiest option but not quite recommended as you shouldn't add the file to your own git repository.
* Use [Jitpack](https://jitpack.io/). The dependency block for gaspunk would be
```gradle
dependencies {
		compile 'com.github.Ladysnake:Gaspunk:master-SNAPSHOT'
	}
```
* Use the [Curseforge Maven Endpoint](https://authors.curseforge.com/docs/api). It's not very good for your sanity though, so only use that if you run out of options somehow.