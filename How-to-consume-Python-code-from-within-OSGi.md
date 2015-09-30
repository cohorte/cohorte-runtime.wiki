### Prepare an OSGi bundle
This is necessary for compilation, and not for run time.

It also makes the programmer's life easier than compiling a simple JAR, as a bundle's JAR file can be found by the bundles symbolic name from within Python, thanks to the method `PythonModuleRepository.get_artifact()` in `cohorte.repositories.python.modules`.

![Compile time vs. Run time](https://raw.githubusercontent.com/ahmadshahwan/images/master/cohorte/dev_vs_run.png)

### Add the JAR file to the classpath of the JVM
### Inscrire ses packages dans les extra OSGi
### Implémenter le service
### Enregistrer l'implémentation Python comme service OSGi