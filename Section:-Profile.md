# Profile Pics 

A leaguer can add, select and delete profile pics. 

## Add 
When a leaguer wants to add a profile pic they:
1. 

## Select 
When a leaguer wants to select a profile pic they
1. 

## Delete 

When a leaguer wants to delete a profile pic they: 
1. Navigate to profile page 
1. Tap on the profile pic avatar 
   - profile pic avatar -> profile pics list 
1. Long tap on one of the pics in the list 
   - profile pic avatar indicates 'deleting' mode 
   - confirmation prompt is displayed 
1.  Tap 'Yes' or 'No'
    1. 'Yes' -> the deleted pic is removed 
    1. 'No' -> Dialog disappears 

## Open Questions 

### Where should the `deleting` state be kept? 

#### Option 1 - keep a separate list of ids that are in "deleting" state 
- `state.profilePage` has list members `profilePicIds` and `deletingProfilePicIds` 

Advantages 
- the db updating the profile list won't automatically wipe out the delete state 

Disadvantages 
- requires extra computation and complexity 
  - on building widgets, each picId must be checked against the 'deleting' list 
  - when the db updates the profile pics we must update the 'deleting' list 

#### Option 2 - keep a "deleting" member in each profile pic object (local only) 

Disadvantages 
- if the db updates the profile pics list for some other reason, it wipes out the delete state 

#### Option 3 - keep a "deleting" member in each profile pic object (local and db) 

## Future Features 

1. Add ability to crop photo 
   1. https://www.youtube.com/watch?v=HCmAwk2fnZc 

