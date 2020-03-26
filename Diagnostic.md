## Diagnostic

This module focuses on reporting event errors. For now, only two event error types are reported.

* ScriptError
* ImageError

The module uses the [core](core) event [bind](core#bind) function to bind to the window to report the error. It sends back an error only, if the handler has valid [ErrorEvent](types#errorevent).
The error message contains, the line number, file, and stacktrace.

## Functions

### start()
```

```

### end()

## Encoding
Every error is encoded, depending on the error type, and added ti the [upload queue](upload#queue)





