# Contributing 

## PRs

### DON'T hide changes in a sea of green 

#### Refactoring that includes file renames will hide your changes as every line in the file is now a new line.
Whenever possible, do a rename refactor in a separate PR.



# Tests 

## Naming (WIP) 

#### Mocks 

- a class (eg. Store) that extends Mock → MockStore 
  - local variables that hold mocks → mockStore 

#### Test doubles other than mocks 

- name what the test double does, eg. StoreKeepsActions 
  - name local variables that hold other test doubles as (eg.) testStore 

## Widget Tests 

### DO have a single file for each widget being tested 

### DO name widget test files as `<widgetname>_test.dart` 

### DO have all tests in a single file under a group named ('<widgetname>') 

### DO use a test description that describes the behaviour being tested 
- such that if the test passes, the expected behaviour is what occurred 
- eg. 'updates switch when a positive data event arrives' 

### DO use a test description that completes a sentence starting with '<widgetname>' 
- in combination with the group name, the test description above will print: 
  - `<widgetname> updates switch when a positive data event arrives` 



# Architecture 

## Data classes 

#### Models, enums and actions should all be data classes 
- keep logic to the middleware & reducers
- converting to other types can be done with extensions 
- it's important we stick to this as we don't test any of the models, enums or actions (and the corresponding coverage info is not included) 
