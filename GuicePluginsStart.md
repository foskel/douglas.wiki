# Getting Started
First, we need to create a Guice `Injector`. We have two Guice `Module`s: `PluginsModule` and `DouglasModulesModule`. The first provides bindings for the plugin system and the latter for the module system.

```java
Injector injector = Guice.createInjector(new PluginsModule(), new DouglasModulesModule());
```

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
package myorganization.myplugin;

import com.github.foskel.douglas.plugin.AbstractPlugin;

public final class MyPluginClass extends AbstractPlugin  {

    @Override
    public void load() {
        System.out.println(this.getClass().getSimpleName() + " loaded.");
    }

    @Override
    public void unload() {
        System.out.println(this.getClass().getSimpleName() + " unloaded.");
    }
}
```

That's it! Now we know `MyPlugin` is functional, and is ready to be loaded. We'll load them using a `PluginManager`, where we also can unregister and find plugins. You can get one by `@Inject`ing it:

```java
import com.github.foskel.douglas.plugin.PluginManager;
import javax.inject.Inject;

public class PluginLoadingEnvironment {
    private final PluginManager pluginManager;

    @Inject
    public PluginLoadingEnvironment(PluginManager pluginManager) {
        this.pluginManager = pluginManager;
    }
}
```

You will have to specify a directory in where the plugin JAR files will be, we will be using `plugins` as one:

```java
Path directory = Paths.get("plugins");

pluginManager.load(directory);
```

If we compile `MyPlugin` and put it inside `plugins` at the moment of running the code above, it should print *MyPlugin loaded.* to the console, meaning that it succeeded loading.

Finally, to unload all the plugins we can simply run `pluginManager.unload();`.