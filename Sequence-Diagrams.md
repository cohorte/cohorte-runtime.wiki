[Home](Home)
# Sequence Diagrams

## Cohorte start-up
The entry point to a cohorte session is the validation of a `TopComposer` component.

![Cohorte Start-up](https://raw.githubusercontent.com/ahmadshahwan/cohorte-runtime/master/uml/Cohorte%20Start-up.png)

## Send out components to nodes
The top composer then sends each component to its appropriate `NodeComposer`, based on its node name. This either happens on start-up (if the appropriate node composer is already up), or whenever such a composer is available.

![Initiate Components (Node)](https://raw.githubusercontent.com/ahmadshahwan/cohorte-runtime/master/uml/Instantiate%20Components.png)
