# Getting Started
Douglas loads extensions through JAR files. All the information about an extension is located in a *manifest* file, regularly `<jar file>/META-INF/plugin.xml`, which contains essential information like the location of the main class; it should look like this:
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
We also need `myorganization.myplugin.MyPluginClass` to implement the plugin model interface, `Plugin`:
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
We can load `MyPlugin` using a `PluginManager`, which can also unregister and find other plugins; the standard way of creating one is by using `Douglas.newPluginManager()`:
```java
PluginManager pluginManager = Douglas.newPluginManager();
```
Now, `MyPlugin` and other plugins inside `myPlugins` will be loaded:
```java
pluginManager.load(Paths.get("myPlugins"));
```
Finally, to unload all the plugins we call `pluginManager.unload();`.