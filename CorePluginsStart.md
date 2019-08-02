# Getting Started
We load extensions through JAR files. All the information about them is located in a *manifest* file, regularly `META-INF/plugin.xml`, which contains essential information like the location of the main class. It should look like this:

```xml
<plugin>
    <main>myorganization.myplugin.MyPluginClass</main>

    <descriptor>
        <groupId>myorganization</groupId>
        <artifactId>myplugin</artifactId>
        <version>0.1.0-SNAPSHOT</version>
        <name>MyPlugin</name>
    </descriptor>
</plugin>
```

To create a functional extension, you also need `myorganization.myplugin.MyPluginClass` to implement the plugin model interface, `Plugin`

```java
package myorganization.myplugin;

import com.github.foskel.douglas.plugin.AbstractPlugin;

public final class MyPluginClass extends AbstractPlugin  {

    @Override
    public void load() {}

    @Override
    public void unload() {}
}
```

Now `MyPlugin` is fully functional. You can load it using a `PluginManager`, which can also unregister and find other plugins. The standard way of creating one is the following:

```java
PluginManager pluginManager = Douglas.newPluginManager();
```

You must specify a directory for the plugin files to be. We'll use `plugins` for now:

```java
Path directory = Paths.get("plugins");

pluginManager.load(directory);
```

Finally, to unload all the plugins we can simply run `pluginManager.unload();`.