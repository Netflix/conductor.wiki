Looking ahead at 2017, the following is on our roadmap for the Q1.  

* JSON Path based expressions for handling task inputs and workflow outputs (so you can define an input key to a task with a JSON path)
* Along the same line as above, support for defining more complex task inputs.  e.g.
```json
{
   "paramA": {
      "requestId": "${requestTask.output.requests[0]}",
      "encodeOnly": true,
      "output": "${workflow.input.outputLocation}"
   }
}
```
* Ability to capture task execution logs.  Allow storing execution context as well as JSON structured data from task execution - which can be useful for troubleshooting and capturing large amount of task data (which will be unsuitable for passing around as task output)
* Automatically trigger workflow execution based on a condition such as completion of a specific workflow or a completion of a specific task in another workflow.  (a.k.a. IoC for workflows)
* Framework for testing workflows and support for feature stacks