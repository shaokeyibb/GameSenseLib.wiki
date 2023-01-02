Welcome to the GameSenseLib wiki!

GameSenseLib is a flexible, extensible, modular open source Minecraft Bukkit MiniGame development library.

## Hook into GameSenseLib

[![](https://jitpack.io/v/shaokeyibb/GameSenseLib.svg)](https://jitpack.io/#shaokeyibb/GameSenseLib)

### Import with Maven:

Put these into your `pom.xml` and replace `{{Tag}}` to the version listed above.

```xml
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>
    <dependencies>
        <dependency>
            <groupId>com.github.shaokeyibb</groupId>
            <artifactId>GameSenseLib</artifactId>
            <version>{{Tag}}</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
```

### Import with Gradle:

Put these into your `build.gradle` or `build.gradle.kts` (by your own way) and replace `{{Tag}}` to the version listed above.

```groovy
repositories {
    maven {
        url = 'https://jitpack.io'
    }
}

dependencies {
    compileOnly 'com.github.shaokeyibb:GameSenseLib:{{Tag}}'
}
```

## Set GameSenseLib as a depend

Go to your `plugin.yml` of your plugin, and add following lines:

```yml
depend:
- GameSenseLib
```

That will make GameSenseLib a dependency of your plugin.

## Start your journey

- [Introducing Flows and Modules](https://github.com/shaokeyibb/GameSenseLib/wiki/Introducing-Flows-and-Modules)
