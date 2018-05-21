# Getting Started
In Douglas, we load extensions through JAR files. All the information about them is located inside a *manifest* file, which regularly is inside `META-INF/plugin.xml`. The manifest contains essential information, like the main class location, and descriptor information, such as it's `groupId` or `artifactId`. It should look like this:

```xml
<plugin>
    <main>MyPluginClass</main>
    <packageId>myorganization.myplugin</packageId>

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
package my.organization.myplugin;

import com.github.foskel.douglas.plugin.AbstractPlugin;

public final class MyPluginClass extends AbstractPlugin  {

    @Override
    public void load() {
        System.out.println("Loading " + this.getClass().getSimpleName());
    }

    @Override
    public void unload() {
        System.out.println("Unloading " + this.getClass().getSimpleName());
    }
}
```

That's it! Now we know `MyPlugin` is functional, and is ready to be loaded. We'll load them using a `PluginManager`, where we also can unregister and find plugins. The standard way of creating one is the following:

```
PluginManager pluginManager = Douglas.newPluginManager();
```