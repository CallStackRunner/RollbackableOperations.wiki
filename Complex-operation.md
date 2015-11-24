**Complex operation** represents some composite operation, which can be an aggregation both of atomic and complex operations (yeah, with unlimited nesting).
Instead of defining execution and rollback handlers (like for [atomic ones](https://github.com/CallStackRunner/RollbackableOperations/wiki/Atomic-operation)) for such kind of operations, you already have an implemented way of processing:

## Execution
"Grab all operations that are associated with this complex operation and try to execute them in order they specified before. If any operation is failed, grab all previous successfully executed operations and try to rollback them in reverse order."

Some unmentioned features of execution processing:

1. You are able to configure "do not rollback if some operation is failed"
2. By default in a case of some operation failure the set of rollbacking operations is not containing failed operation itself. You are able to configure "do rollback for failed operation too"
3. Rolling back of previous operations actually can be failed also. Such case is taken into account: rolling back process will break and return OperationResult, containing information about 2 reasons: the reason of execution failure and a reason of rolling back failure.

## Rollback
"Grab all operations that are associated with this complex operation and try to rollback them in order reverse the order they are specified before. If any operation rollback is failed then consider the whole complex operation rollback as failed"

## Examples
* [Example of usage](https://github.com/CallStackRunner/RollbackableOperations/blob/master/RollbackableOperations.Examples/ComplexOperationsUsage.cs)
* [Example of nested complex operations usage](https://github.com/CallStackRunner/RollbackableOperations/blob/master/RollbackableOperations.Examples/NestedComplexOperationsUsage.cs)
* [Example of complex operation execution failure handling](https://github.com/CallStackRunner/RollbackableOperations/blob/master/RollbackableOperations.Examples/OperationsExecutionFailureHandling.cs)
* [Example of failed operation self-rollback configuration](https://github.com/CallStackRunner/RollbackableOperations/blob/master/RollbackableOperations.Examples/FailedOperationsSelfRollbackConfiguration.cs)
* [Example of execution rollback failure handling](https://github.com/CallStackRunner/RollbackableOperations/blob/master/RollbackableOperations.Examples/ExecutionRollbackFailureHandling.cs)