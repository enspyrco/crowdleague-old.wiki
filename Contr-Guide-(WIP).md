
# Contributing 
## PRs
### DON'T hide changes in a sea of green
#### Refactoring that includes file renames will hide your changes as every line in the file is now a new line.
Whenever possible, do a rename refactor in a separate PR.

# Tests 
## Widget Tests 
### DO have a single file for each widget being tested 

### DO name widget test files as `<widgetname>_test.dart` 

### DO have all tests in a file under a group ('<widgetname>') 

### DO use a test description that describes the behaviour being tested 
- eg. 'updates switch when a positive data event arrives' 

### DO use a test description that assumes it is the end of a sentence starting with '<widgetname>'
- so, in combination with the group name, the test description above will print: 
  - <widgetname> updates switch when a positive data event arrives 
