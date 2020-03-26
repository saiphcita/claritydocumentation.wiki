## Diagnostic

This module focuses on reporting event errors. For now, only two event error types are reported.

* ScriptError
* ImageError

The module uses the [core](core) event [bind](core#bind) function to bind to the window to report the error. It sends back an error only, if the handler has valid [ErrorEvent](types#errorevent).
The error message contains, the line number, file, and stacktrace. 

The module has the following functions and Helper module to complete its objective:

## Functions

*start(): This function focuses on starting the diagnostic process.

*end(): This function focuses on terminating the diagnostic process. 

## Encoding
This Helper Modules focuses on encoding every error depending on the error type, and adds it to the [upload queue](upload#queue)





