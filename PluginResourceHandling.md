# Resource Handling
To avoid conflicts between class loaders, Douglas offers an alternative for resource loading. With the default implementation of `ResourceHandler`, you can retrieve resources by creating static fields annotated with `@Resource(path)` in your plugin's main class. If the type of a `@Resource`-annotated field is not `URL` or `InputStream`, a method with one parameter of type `URL` or `InputStream` must be specified by adding a `converter` value to the annotation; for example:

```java
public final class MyPlugin extends AbstractPlugin {
    
    @Resource("test.txt")
    private static InputStream resourceAsInputStream;

    @Resource("test.txt")
    private static URL resourceAsURL;

    @Resource(value = "test.txt", converter = "wrapURL")
    private URLContainer mappedURLResource;

    @Resource(value = "test.txt", converter = "wrapInputStream")
    private InputStreamContainer mappedInputStreamResource;

    @Override
    public void load() {}

    @Override
    public void unload() {}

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