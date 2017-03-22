## 2017 Q1/2.  

1. JSON Path based expressions for handling task inputs and workflow outputs (so you can define an input key to a task with a JSON path)
2. Along the same line as above, support for defining more complex task inputs.
3. Ability to capture task execution logs.  Allow storing execution context as well as JSON structured data from task execution - which can be useful for troubleshooting and capturing large amount of task data (which will be unsuitable for passing around as task output)
4. Automatically trigger workflow execution based on a condition such as completion of a specific workflow or a completion of a specific task in another workflow.  (a.k.a. IoC for workflows)
5. Framework for testing workflows.  Unit testing framework for Task worker development (Java only)
6. Support for feature stacks for better testing feature branches for workers.
7. Streamlined worker interface (in Java) for property driven configuration. 
8. Enhancements to the user interface to support new features and minor fixes for usability.
9. Self-contained docker image with a Conductor server which can be used along with Dynomite & Elasticsearch docker images
10. Conductor server binaries that can be run as a standalone Java process.