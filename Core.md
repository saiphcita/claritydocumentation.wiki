This module has the main responsibility of structuring the events that happen on your website. An event involves a particular action that a user did on your site (e.g., scroll your site, or click an image.)


In order to do this, this module does three main things: (1) check browser compatibility with clarity; (2) check  time statistics (Notice that the time statistics of each event is later used by the [decode module](decode) in order to replay the events; and (3) schedule error processing events. The error processing events that this module schedules are: (a) ScriptError; and (b) ImageError. The module uses the [core](core) event [bind](core#bind) function to bind to the window to report the error. It sends back an error only, if the handler has valid [ErrorEvent](types#errorevent).
The error message contains, the line number, file, and stacktrace.

In order to conduct these three main things. The modules has the following sub-modules:

## task

The **task** submodule is responsible of scheduling events (i.e., ordering the events that happened on your site). The scheduling of events is done using a priority queue, ordered by the priority of each task related to the event. 

This sub-module has inside a series of functions that help it to complete these responsabilities.

#### schedule ()

The schedule function, receives the [task](types#task), and the priority, if a priority is not defined, the priority is set to ```Priority.Normal```. If the task is already in the task priotity queue, the function terminates, and is not added to the queue.
Then, if there is no task running, and Clarity is not in pause state, we extract the next task from the queue and execute it synchronously. Ensuring that we don't yield during the thread unload event. Notice that the purpose of task is to track the durations of events, from when the event starts, till when it will end. 

#### pause()

Pause the current task, and sets current executing function to resumeResolver. 

#### resume()

If a task is paused, this function calls resumeResolve(), to execute the paused task, after the task terminates, the functional internally calls run, which in turn pulls the next function from the priority queue.

#### shouldYield(method: Metric)

Returns true if the function has been running more time than the allotted time, which is defined by the [Clarity config.longtask](clarity#config)), otherwise returns false.

#### start(method: Metric)

sets the `start` time to `performance.now()`, `calls` to 0, and `yield` to `config.longtask` for `method`. Calling `start` doesn't schedule to execute the function, it just initialize parameters,

#### restart(method: Metric)

Internally calls `start` for `method`, and increments the value of `calls` by one. 

#### reset()

clears 
* tracker
* queuedTask
* activeTask
* pauseTask



## event

The **event** submodule that keeps track of all event listeners added, 
the Module declares a local Module array, ```bindings```, which stores the event listeners. The array bindings is then used to remove the event listener with the reset function.
This module also has a set of functions that help it to execute and complete its work:


#### bind()
Adds an event listener to `target`, and measures the time the event takes using the [measure](#measure) submodule.

#### reset()
Removes all event listeners  added by [bind](#bind).

## Measure
The **Measure** submodule, measures the time it takes to execute the function using `performance.now()`. It then uses the function metric to accumulate total duration, and the function invoke statistics. 
Measure is a good way to identify processes that are taking longer than expected. You can use the [Clarity config.longtask](clarity#config)) config paramenter, to track tasks that take longer than the defined `config.longtask` parameter. If the duration of the task is longer than the`config.longtask`, the task is also added to the `Metric.LongTaskCount` and the new max is set to MaxThreadBlockDuration. 

The submodule utilizes the following helper module to help it execute its tasks:

## Metric

This is a helper module, used by [Measure](measure) and other modules, to track certain metrics, defined by the [Metric enum module](enum#metric):

* DataDuration
* TotalDuration
* InvokeCount

This helper module has the following functions that help it to complete its tasks:
#### count(metric: Metric, increment: Number)

Keeps a count of all calls given a specific `metric`, increments the number of calls by an `increment` amount.

#### accumulate(metric: Metric, increment: Number)

Has the same definition as [count](#count).

#### max(metric: Metric, value: Number)

stores the max value given a specific metric.

#### track(metric: Metric)

Sets a flag to track a specific metric.


#### compute()
Calls encode passing the [Event.Metric  event](#encode-metric)

#### reset()

Just clears metrics set to track, sets `update = []`.



#### start() 

Sets `data = {}`
#### end()

Sets `data = {}`



## Encoding
Is another helper module that facilitates encoding errors. Every error is encoded, depending on the error type, and added to the [upload queue](upload#queue).





