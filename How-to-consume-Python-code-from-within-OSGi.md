### Prepare an OSGi bundle
This is necessary for compilation, and not for run time.

It also makes the programmer's life easier than compiling a simple JAR, as a bundle's JAR file can be found by the bundles symbolic name from within Python, thanks to the method `PythonModuleRepository.get_artifact()` in `cohorte.repositories.python.modules`.

![Compile time vs. Run time](https://raw.githubusercontent.com/ahmadshahwan/images/master/cohorte/dev_vs_run.png)

### Add the JAR file to the classpath of the JVM
```
        # Find the Herald API JAR file
        herald_jar = self._repository.get_artifact(HERALD_EVENT_API)
        classpath.append(herald_jar.file)
        # Start the JVM
        self._start_jvm(configuration.get('vm_args'), classpath,
                        configuration.get('vm_properties'))
```
### Add the package to OSGi's `Extra-Packages`
This is necessary because bundles within OSGi are not accessible through JPype. Thus, during runtime, the API bundle is made accessible to bundles with OSGi through the `Extra-Packages` property.
```
# Prepare the "extra system package" framework property
osgi_properties.put(
    FRAMEWORK_SYSTEMPACKAGES_EXTRA,
    "{0}; version=1.0.0, {1}; version=1.0.0"
    .format(PYTHON_BRIDGE_BUNDLE_API, HERALD_EVENT_BUNDLE_API))
```
### Implémenter le service
### Enregistrer l'implémentation Python comme service OSGi