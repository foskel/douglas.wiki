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
You can load `MyPlugin` using a `PluginManager`, which can also unregister and find other plugins. You should get one using your dependency-injection API, e.g.:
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
**NOTE**: Since this implementation of Douglas only uses JSR-300 annotations and doesn't target any dependency-injection API, you will have to setup the bindings on your own.

You must specify a directory for the plugin files to be. We'll use `plugins` for now:
```java
Path directory = Paths.get("plugins");

pluginManager.load(directory);
```
Finally, to unload all the plugins we call `pluginManager.unload();`.