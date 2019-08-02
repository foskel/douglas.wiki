# Getting Started

First, we need to create a Guice `Injector`. We'll include two Guice `Module`s: `PluginsModule` and `DouglasModulesModule`. The former provides bindings for the plugin system and the latter for the module system.
```java
Injector injector = Guice.createInjector(new PluginsModule(), new DouglasModulesModule());
```
Douglas loads extensions through JAR files. All the information about them is located in a *manifest* file, regularly `META-INF/plugin.xml`, which contains essential information like the location of the main class. It should look like this:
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
We also need `myorganization.myplugin.MyPluginClass` to implement the plugin model interface, `Plugin`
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
We can load `MyPlugin` using a `PluginManager`, which can also unregister and find other plugins. We'll get one by `@Inject`ing it:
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
Now, `MyPlugin` and other plugins inside `myPlugins` will be loaded
```java
Path myPluginsContainingDirectory = Paths.get("plugins");
pluginManager.load(myPluginsContainingDirectory);
```
Finally, to unload all the plugins we call `pluginManager.unload();`.