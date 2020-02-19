## Core

projectId: The project id used as an identifier, this is specific for clarity projects created with through the Microsoft Clarity Website, all uploaded json packages contain the projectId, for identification purposes for the backend.

longtask: number in milliseconds that sets the limit for clasifing a task as long.


---

Module that has many responsabilities, that checks browser compatibility with clarity, as well as time statistics. The time statistics of each event is later used by the [decode module](decode) in order to replay the events.

It also schedules the events

* ScriptError
* ImageError

The module uses the [core](core) event [bind](core#bind) function to bind to the window to report the error. Sends back an error only, if the handler has valid [ErrorEvent](types#errorevent).
The error message contains, the line number, file, and stacktrace.

## Submodules

### task

Is to schedule events, using a priority queue, ordered by the priority of each task. 

#### schedule

The schedule function, recieves the [task](types#task), and the priority, if a priority is not defined, the priority is set to ```Priority.Normal```. If the task is already in the task priotity queue, the function terminates, and is not readed to the queue.
Then, if there is no task running, and Clarity is not in pause state, we extract the next task from the queue and excecute it synchronosly. Ensuring that we don't yield during the thread unload event.

using the schdedule functions
The purpose of task is to track the durations of events, From when the event starts, till it ends. 

#### pause()

Pause the current task, and sets current excecuting function to resumeResolver. 

#### resume()

If a task is paused, this function calls resumeResolve(), to excecute paused task, after the task terminates, the functional internally calls run, which in turn pulls the next function from the priority queue

#### shouldYield(method: Metric)

Returns true if the function has been running more time than the aloted time, which is defined by the [Clarity config.longtask](clarity#config)), otherwise returns false.

#### start(method: Metric)

sets the `start` time to `performance.now()`, `calls` to 0, and `yield` to `config.longtask` for `method`. Calling `start` doesn't schedule no excecute the function, it just initialize parameters,

#### restart(method: Metric)

Internally calls `start` for `method`, and increments the value of `calls` by one. 

#### reset()

clears 
* tracker
* queuedTask
* activeTask
* pauseTask



### event

Module that keeps track of all event listeners added, 
the Module declares a local Module array, ```bindings```, which stores the event listeners. The array bindings is the used to remove the event listener with the reset function
the function 
#### bind()

Adds an event listener to `target`, and measure the time the event takes using the [measure](#measure) submodule
#### reset()

Removes all event listeners  added by [bind](#bind).

### Measure

Measure the time it takes to excecute the function using `performance.now(). It then uses metric to accumulate total duration, and function invoke statistics. 
Measure is a good way to identify processes that are taking longer than expected. Using the [Clarity config.longtask](clarity#config))
 config paramenter, can be set to track task that take longer than the defined `config.longtask` parameter.
If the duration of the task is longer than the`config.longtask`, the task is also added to the `Metric.LongTaskCount`
and the new max is set to MaxThreadBlockDuration

### Metric

This is a helper module, used by [Measure](measure) and other modules, to track certain metrics, defined by the [Metric enum module](enum#metric) 
:

* DataDuration
* TotalDuration
* InvokeCount

#### count(metric: Metric, increment: Number)

Keeps a count for all calls given an specific `metric`, increments the number of calls by an `increment` amount.

#### accumulate(metric: Metric, increment: Number)

Has the same definition as [count](#count)

#### max(metric: Metric, value: Number)

stores the max value given an specific metric

#### track(metric: Metric)

Sets a flag to track specific metric.


#### compute()
Calls encode passing the [Event.Metric  event](#encode-metric)

#### reset()

Just clears metrics set to track, sets `update = []`.



#### start() 

Sets `data = {}`
#### end()

Sets `data = {}`

### Task



```

```

### end()

## Encoding
Every error is encoded, depending on the error type, and added ti the [upload queue](upload#queue)





