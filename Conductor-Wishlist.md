`Note: If you're interested in contributing to any of the items below, Please open an issue with label:enhancement, with a brief description of your approach. Here are the guidelines for contributions: https://github.com/Netflix/conductor#contributions`

# Usability

1. Advanced Eventing with Event Aggregation and Distribution.
   * The idea is to allow a task to wait for multiple events, or to execute several tasks with one event.
2. UI Improvements:
   * Creating Metadata objects from UI.
   * Support for starting Workflows from UI and other improvements.
3. New Task types like GOTO, Loop etc.
4. Support for reusable commonly used tasks like Email, DatabaseQuery etc.
5. Push based task scheduling interface.
6. Version control support for workflows.
7. Support for implementing workers with Functions-as-a-Service providers (eg: AWS Lambda).
8. Validating Task inputKeys and outputKeys.
9. Mutable Workflow level parameters. 
    * At the moment, Workflow input parameters are passed at start, and tasks can refer Workflow inputs or upstream Task outputs. But, it would be nice to have Workflow level parameters that tasks can share. For eg: Task_1 can update a global parameter that can be used by Task_2.
10. Implementing MetadataDAO in Cassandra.
11. Pluggable Notifications on Task completion.
12. Python client in Pypi.
13. Streamlined worker interface (in Java) for property driven configuration.
14. Worker lease extension mechanism - Ability for the workers to continue working on a task beyond configured responseTimeoutSeconds, by renewing their lease time.


# Security

1. Pluggable authentication and authorization.

# Performance & Scalability

1. Provide clean distributed locking implementation supported by [Redlock](https://redis.io/topics/distlock) in Dynomite. [1137](https://github.com/Netflix/conductor/issues/1137)
2. Using above, fix concurrent workflow decide issue, that results in inconsistencies like [759](https://github.com/Netflix/conductor/issues/759).
3. Revisit decider queue and the need for workflow sweeper, current approach introduces constant load on persistence layer especially where there is large volume of running workflows.
4. Consider rewriting event handling framework to handle at better scale.
5. Provide archival service module with default implementation of archiving workflows to elastic search immediately on completion.


# Operability
1. Kibana dashboard template to get started with Elastic search workflow data.
2. Admin dashboard in the UI to show the outliers.

# Validations and Testing

1. Dry runs: Ability to evaluate Workflow definition without actually running it.
