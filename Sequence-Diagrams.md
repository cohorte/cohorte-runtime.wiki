[Home](Home)
# Sequence Diagrams

## Cohorte start-up
The entry point to a cohorte session is the validation of a `TopComposer` component.

![Cohorte Start-up](https://raw.githubusercontent.com/ahmadshahwan/cohorte-runtime/master/uml/Cohorte%20Start-up.png)

## Send out components to nodes
The top composer then sends each component to its appropriate `NodeComposer`, based on its node name. This either happens on start-up (if the appropriate node composer is already up), or whenever such a composer is available.

![Initiate Components (Node)](https://raw.githubusercontent.com/ahmadshahwan/cohorte-runtime/master/uml/Instantiate%20Components.png)

Which isolate takes which component is decided by an `IsolateDistributor` component, that goes through a voting process.

![Node Distributes Components](https://raw.githubusercontent.com/ahmadshahwan/cohorte-runtime/master/uml/Node%20Distribute%20Components.png)
![Voting for Isolates](https://raw.githubusercontent.com/ahmadshahwan/cohorte-runtime/master/uml/Distribute%20Components.png)

## Update isolate's components
For isolate that already exist, node composer sends a list of components to be instantiated to an `IsolateComposer` component.

![Update Isolate](https://raw.githubusercontent.com/ahmadshahwan/cohorte-runtime/master/uml/Update%20Isolate's%20Components.png)