Phantom supports making nested calls to deployed handlers. This is often used where a handler receiving a request needs to invoke functionality implemented by one or more handlers either synchronously or asynchronously. This feature is supported via the `TaskContext` interface.

An implementation of `TaskContext` is initialized at the end of Phantom bootstrap sequence that may be used to invoke any registered handler in the registry via its command name and appropriate call parameters.
A sample use of the 'TaskContext' within a handler to invoke methods supported by the sample `ArithmeticTaskHandler` is as follows:

```xml
Map<String,String> paramsMap = new HashMap<String,String>();
paramsMap.put("num1", String.valueOf(20));
paramsMap.put("num2", String.valueOf(10));
TaskContextFactory.getTaskContext().executeCommand("subtract", null, paramsMap);
// execute another command asynchronously
TaskContextFactory.getTaskContext().executeAsyncCommand("multiply", null, paramsMap);

// note that commands "subtract" and "multiply" used in the illustration above 
// must be supported by any of the deployed handlers. The calls will fail otherwise
```