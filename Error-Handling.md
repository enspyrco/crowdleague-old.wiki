# Problems 

## Catching Errors 

Can we wrap the whole app in something that catches errors and adds a problem to the state? 
- review catcher for this 
- alternatively let Sentry crash reporting handle this kind of error? 
  - [Report errors to a service - Flutter](https://flutter.dev/docs/cookbook/maintenance/error-reporting) 

## Displaying Problems 

### Actions 

`AddProblem`
- `_displayAddedProblem` middleware dispatches `DisplayProblem`
- `_` reducer adds the problem to `appState.problems`

`DisplayProblem`
- `_displayProblem` middleware calls `NavigationService.display(problem)`
  - awaits the returned `Future<ReduxAction>` and dispatches the result

`RemoveProblem`
- `_removeProblem` middleware checks if there are any more problems in the list and if so, dispatches an action to display

### Actions dispatched after problem displayed 

- usually this will complete to a `RemoveProblem` action 
- other possibilities are `AcknowledgeProcessingFailure` action 
  - middleware sets the ProcessingFailure status to 'seen'

## Upload Failures 

An upload failure will result in an `UpdateUploadTask` with type: UploadTaskUpdateType.failure 

Middleware checks each `UpdateUploadTask` and when failure is found a `Problem` is created and dispatched in an `AddProblem` action. 
