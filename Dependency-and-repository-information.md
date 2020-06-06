See below for the dependency information for Maven and Gradle.

## Table of contents
* [Maven](#maven)
* [Gradle](#gradle)
* [Not using a build system?](#not-using-a-build-system)

## Maven
Add the following to the `<repositories>` section of your `pom.xml` file:

```xml
<repository>
    <id>codemc-repo</id>
    <url>https://repo.codemc.io/repository/maven-public/</url>
</repository>
```

Add the following dependency to the `<dependencies>` section:

```xml
<dependency>
    <groupId>nl.rutgerkok</groupId>
    <artifactId>worldgeneratorapi</artifactId>
    <version>1.0</version>
    <scope>provided</scope> <!-- Important, otherwise WorldGeneratorApi will be placed in your JAR file if you're using maven-shade-plugin -->
</dependency>
```

Make sure to change the version of WorldGeneratorApi to the version you want. The latest release is currently ![Latest release](https://img.shields.io/github/release/rutgerkok/WorldGeneratorApi.svg).

## Gradle
You need to have both a `repositories` and a `dependencies` section. If you've already added Bukkit, those sections should both already be there.

Add the following to the repositories section:

```groovy
maven {
    url = "https://repo.codemc.io/repository/maven-public/" 
}
```

Add the following to the dependencies section:

```groovy
compile 'nl.rutgerkok:worldgeneratorapi:1.0'
```

Make sure to change the version of WorldGeneratorApi to the version you want. The latest release is currently ![Latest release](https://img.shields.io/github/release/rutgerkok/WorldGeneratorApi.svg).

# Not using a build system?
In Eclipse, no build system is used by default. (Well, technically Eclipse *is* a build system too.) Add the WorldGeneratorApi.jar file to the build path, in the same way as you added Bukkit. When exporting your project, make sure that you don't include WorldGeneratorApi in your plugin.

