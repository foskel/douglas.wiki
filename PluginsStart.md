# Getting Started
In Douglas, we load extensions through JAR files. All the information about them is located inside a *manifest* file, which regularly is located in `META-INF/plugin.xml`. The manifest contains essential information, like the main class location, and descriptor information, such as it's `groupId` or `artifactId`. It should look like this:

```xml
<plugin>
    <main>MainClass</main>
    <packageId>my.organization.myplugin.mainclasspackage</packageId>

    <descriptor>
        <groupId>my.organization</groupId>
        <artifactId>myplugin</artifactId>
        <version>0.1.0</version>
        <name>MyPluginName</name>
    </descriptor>
</plugin>
```

