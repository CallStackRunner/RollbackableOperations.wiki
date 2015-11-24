Atomic operation represents an operation that can not be decomposed into the smaller parts.
Usually such operation has an execution handler and a rollback handler, for -- guess what -- execution and rolling changes back respectively.
Those handlers usually defined by you and could be invoked separately, but, of course, in a common way you are invoking execution handler first and, if necessary, rollback handler then.

TODO: examples, success/failure criteria