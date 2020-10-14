# Code Style 

#### Follow [Effective Dart: Style](https://dart.dev/guides/language/effective-dart/style)

#### [DO format your code using dartfmt](https://dart.dev/guides/language/effective-dart/style#do-format-your-code-using-dartfmt)

#### Organised Imports 
- follow [Effective Dart: Style | Dart](https://dart.dev/guides/language/effective-dart/style), ie: 
  - [DO place “dart:” imports before other imports](https://dart.dev/guides/language/effective-dart/style#do-place-dart-imports-before-other-imports)
  - [DO place “package:” imports before relative imports](https://dart.dev/guides/language/effective-dart/style#do-place-package-imports-before-relative-imports) 
  - [DO specify exports in a separate section after all imports](https://dart.dev/guides/language/effective-dart/style#do-specify-exports-in-a-separate-section-after-all-imports)
  - [DO sort sections alphabetically](https://dart.dev/guides/language/effective-dart/style#do-sort-sections-alphabetically)
- CONSIDER using the VS Code Flutter extension and adding `"editor.codeActionsOnSave": { "source.organizeImports": true }`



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
