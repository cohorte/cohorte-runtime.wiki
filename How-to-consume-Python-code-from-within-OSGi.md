### Prepare an OSGi bundle
This is necessary for compilation, and not for run time.

It also makes the programmer's life easier than compiling a simple JAR, as a bundle's JAR file can be found by the bundles symbolic name from within Python, thanks to the method `cohorte.repositories.python.modules.PythonModuleRepository.get_artifact()`.

### L'ajouter au classpath de la JVM
### Inscrire ses packages dans les extra OSGi
### Implémenter le service
### Enregistrer l'implémentation Python comme service OSGi