[Database – Firebase console](https://console.firebase.google.com/u/0/project/adventures-in/database/firestore/data~2Fconversations)

## How might we structure the firestore data for chats?

See [Notes on Notation](#notes-on-notation) if the database notation is new to you.

After reviewing [Choose a data structure  |  Firebase](https://firebase.google.com/docs/firestore/manage-data/structure-data) we tentatively come up with the following: 

So we have gone down the path of using the following structure:

`conversations/{conversationId}/messages/{messageId}` 

where each `conversation` document has members: 
- createdBy: String 
- createdOn: TimeStamp 
- displayNames: List<String>
- photoURLs: List<String>
- uids: List<String>

and
- the `uids` are used to restrict access to the messages collection 

The security rules allow any signed in user to create (but not edit or delete) a conversation doc and only the participants (stored in the doc as `uids`) can read it (2) 
- see [chat_app/firestore.rules](https://github.com/adventuresin/chat_app/blob/master/firestore.rules)

- each `message` doc has members:
  - authorId: String
  - text: String
  - timestamp: TimeStamp

- [ ] TODO: get screenshots for the steps below (could use XD): 

The sequence on the client is: a user taps the '+' FAB and
- navigates to...? 
- ... 
- ...to the Chat Page (which then retrieves the conversation?) 

## Firebase Cloud Function 

See [functions/index.js](https://github.com/adventuresin/chat_app/blob/master/functions/index.js)

When a conversation doc is created, a cloud function triggers and adds a conversation-item doc to the user's collection, ie: 'users/{userId}/conversation-items'

A conversation-item doc has the data needed to display info about the conversation in a user's conversations page (eg. display names and photo urls) and the conversation id in order to retrieve the actual conversation as required. The members are: 
- conversationId: String 
- displayNames: List of Strings 
- photoURLs: List of Strings 
- uids: List of Strings 

# Other Options (not necessarily good ones) 
## choose a different structure 
- just a top level messages collection that contains all messages 
  - not as bad as it might initially seem due to the firestore property that query time depends on the number of docs returned not the collection size 
  - there are other issues though like needing to deal with composite indexes and more complex security rules 

# Everything below here has been copied from an old issue and needs to be updated and cleaned up 

## Still working on 
- we currently loop through all users to get your own user data (so we have the conversationsMap) 
  - this was a quick workaround so we didn't have to worry about the logic of retrieving your own user data and dealing with the potential of that data not existing yet (like when you first sign in) 
  - I think this makes sense as a separate issue 
- removing the assumption of conversations only having 2 participants 
  - change participants to a list - use 'in' (1) 
  - change conversationsMap to a conversations list (I will make a separate issue as this makes the current setup where the ConversationsPage lists users rather than conversations difficult) 
  - or (better I think) change to a subcollection of conversation-items where each document contains the conversationId and all the things needed to show a Conversation Tile in the Conversations Page 
- solve orphans issue 
  - update local data with conversationId 
    - use some state management to update state from the Chat Page? 
    - change the logic to create the conversation doc in the Conversations Page if doesn't exist and set the local data before navigating? 
  - add a check to the cloud function to avoid orphaning a doc 
    - the other user in the conversation could create a new conversation doc, orphaning the old one (seems unlikely and not disastrous, we can always run a cron job or something to detect and remove orphans, also we may well change to a list of conversations rather than a map which won't overwrite map entries) 
    - avoid creating new conversation docs in the cloud function by doing a query for any existing docs with the same participants 
  - consider making the conversationId a hash of the participant userIds (doc ids can be [up to 1500 bytes](https://firebase.google.com/docs/firestore/quotas#limits))

## Notes on notation  

As an example, we currently we have a collection called `users` and each user has a document in that collection that stores their displayName, email, etc. 

The name of the document is their Firebase User Id.  

The notation we are using comes from the Firebase documentation, where referring to a user's document is done with: `/users/{userId}`.  

## Constraints & Limitations 

Some limitations of the Firestore are: 
- collections can only contain documents, no raw values and no other collections 

## References 

1. [The Firebase Blog: Better Arrays in Cloud Firestore!](https://firebase.googleblog.com/2018/08/better-arrays-in-cloud-firestore.html)
2. [Data validation > Use existing data in Firebase Security Rules | Firebase](https://firebase.google.com/docs/rules/data-validation#use_existing_data_in) 
