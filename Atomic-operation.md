Atomic operation represents an operation that can not be decomposed into the smaller parts.
Usually such operation has an execution handler and a rollback handler, for -- guess what -- execution and rolling changes back respectively.

Those handlers usually defined by you and could be invoked separately, but, of course, in a common way you are invoking execution handler first and, if necessary, rollback handler then.

When you invoked execution/rollback, you'll get an OperationResult, containing information about whether the operation is successful or not. If result indicates fail, it also may contain a message with cause. You are able to provide your own messages if your logic allows to do that.

Also there is an implementation of unhandled exception's in handlers you provided. If your handler throws an exception and doesn't caught it, such situation will produce failed OperationResult with message containing exception message.

## Examples
* [Example of usage](https://github.com/CallStackRunner/RollbackableOperations/blob/master/RollbackableOperations.Examples/AtomicOperationsUsage.cs)
* [Example of handling unhandled exceptions in handlers](https://github.com/CallStackRunner/RollbackableOperations/blob/master/RollbackableOperations.Examples/OperationsUnhandledExceptionsHandling.cs)