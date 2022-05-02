⚠️ This is a weird library. Only proceed if you're a masochist.

---

This is a library I made to simplify the process of making Minecraft Plugins, I think. It's named after my girlfriend, because she's a horny midget. Anyway, if you're looking to try it, there are a few ways to get started.

I promise, after you finish setting up, it'll be worth it 😉.

### For the savvy ones
Use [JitPack](https://jitpack.io)!

Gradle:
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.harulol:hikari-library:master-SNAPSHOT'
}
```

Maven:
```xml
<repositories>
    <repository>
	<id>jitpack.io</id>
	<url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.harulol</groupId>
        <artifactId>hikari-library</artifactId>
        <version>master-SNAPSHOT</version>
    </dependency>
</dependencies>
```

### For the weird people
You can choose to download either the latest action build [here](https://github.com/harulol/hikari-library/actions) or the latest release build [here](https://github.com/harulol/hikari-library/releases).

Then add the jar as an **unmanaged** dependency to your IDE of choice.

### For GitHub users
Get the instructions [here](https://github.com/harulol/hikari-library/packages/1098752).

In case it's too unclear, tl;dr: authorize using a **P**ersonal **A**ccess **T**oken in your IDE for this repository: `https://maven.pkg.github.com/harulol/hikari-library`. Make sure to hide the PAT key, that goes without saying.
Then just add the dependency as a usual Maven dependency.