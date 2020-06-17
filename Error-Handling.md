# Problems 

## Catching Errors 

Can we wrap the whole app in something that catches errors and adds a problem to the state? 
- review catcher for this 
- alternatively let Sentry crash reporting handle this kind of error? 
  - [Report errors to a service - Flutter](https://flutter.dev/docs/cookbook/maintenance/error-reporting) 

## Displaying Problems 

A Navigation Middleware fires on `AddProblem` actions and calls `NavigationService.display(problem)`, which returns a Future<ReduxAction> 
- usually this will complete to a `RemoveProblem` action but can be something else, such as an `AcknowledgeProcessingFailure` action (which middleware fires on and sets the ProcessingFailure status to 'seen') 

A Navigation Reducer fires on `AddProblem` actions and add the problem to `appState.problems`


## Uploading Errors 

An error during upload will result in an `UpdateUploadTask` with type: UploadTaskUpdateType.failure 

Middleware checks each `UpdateUploadTask` and when failure is found a `Problem` is created and dispatched in an `AddProblem` action. 
