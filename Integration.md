Douglas offers various implementations of the core API, to adapt it to different application environments easier. We will cover the modules on this repository here:
* `douglas-core` is the core API and has no target environment
* `douglas-guice` should be used with [Guice](https://github.com/google/guice)
* `douglas-dagger` should be used with [Dagger](https://github.com/google/dagger)
* `douglas-inject` should be used with other dependency-injection APIs that support JSR-300 annotations