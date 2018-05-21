# Resource Handling
To avoid conflicts between class loaders, Douglas includes a replacement for classpath resource loading.
With the default implementation of `ResourceHandler`, you can retrieve resources by creating static fields annotated with `@Resource(path)` inside your plugin's main class. If your field's type is not `URL` or `InputStream`, you must create a wrapper method with the original resource as the only parameter and put the method's name as `converter` in the annotation. For example:

```java
import com.github.foskel.douglas.plugin.AbstractPlugin;
import com.github.foskel.douglas.plugin.impl.resource.Resource;

import java.io.InputStream;
import java.net.URL;

public final class MyPlugin extends AbstractPlugin {
    
    @Resource("test.txt")
    private static InputStream resourceAsInputStream;

    @Resource("test.txt")
    private static URL resourceAsURL;

    @Resource(value = "test.txt", converter = "wrapURL")
    private URLContainer resourceWrappedToURLContainer;

    @Resource(value = "test.txt", converter = "wrapInputStream")
    private URLContainer resourceWrappedToInputStreamContainer;

    @Override
    public void load() {
    }

    @Override
    public void unload() {
    }

    private static URLContainer wrapURL(URL url) {
        return () -> url;
    }

    private static InputStreamContainer wrapInputStream(InputStream inputStream) {
        return () -> inputStream;
    }

    @FunctionalInterface
    private interface URLContainer {
        URL getUrl();
    }

    @FunctionalInterface
    private interface InputStreamContainer {
        InputStream getInputStream();
    }
}
```