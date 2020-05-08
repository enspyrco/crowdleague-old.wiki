[Database – Firebase console]()

# Structuring data in the Firestore 
## Structuring Conversations 

### Conversations 

Conversations are collections of messages: `conversations/{conversationId}/messages/{messageId}` 

where each `conversation` document has members: 
- `createdBy`: String 
- `createdOn`: TimeStamp 
- `displayNames`: List of Strings
- `photoURLs`: List of Strings 
- `uids`: List of Strings (used to restrict access to the messages collection)  

[firestore.rules](https://github.com/nickmeinhold/crowdleague_public/blob/master/firestore.rules)
- any signed in user can create (but not edit or delete) a conversation doc 
- only the participants (stored in the doc as `uids`) can read it (2) 

### Messages 

Each `message` doc has members:
  - `authorId`: String
  - `text`: String
  - `timestamp`: TimeStamp

[firestore.rules](https://github.com/nickmeinhold/crowdleague_public/blob/master/firestore.rules)
- participants can `create` and `read` 
- no-one can `update` or `delete`

## User Flows 

<img width="987" alt="Screen Shot 2020-05-03 at 4 26 41 pm" src="https://user-images.githubusercontent.com/1059276/80907479-e6625b00-8d5a-11ea-8c8c-ce212af6529d.png">

- user navigates to the Conversations Page 
- a `+` FAB navigates to a New Conversation page 
- the user selects friends to create a conversation
- the user hits the `tick` FAB 
- user is auto-navigated to the Conversation page 
- entering text adds to the conversation 

## Firebase Cloud Function 

See [functions/src/index.ts](https://github.com/nickmeinhold/crowdleague_public/blob/master/functions/src/index.ts)

When a conversation doc is created, a cloud function triggers and adds a `conversation-item` doc to the user's collection, ie: `users/{userId}/conversation-items`

A `conversation-item` doc has the data needed to display the UI of a conversation item in the user's conversations page (ie. display names and photo urls). 

The members are: 
- `conversationId`: String (used to retrieve the actual conversation as required)
- `displayNames`: List of Strings 
- `photoURLs`: List of Strings 
- `uids`: List of Strings 

## References 

1. [The Firebase Blog: Better Arrays in Cloud Firestore!](https://firebase.googleblog.com/2018/08/better-arrays-in-cloud-firestore.html)
2. [Data validation > Use existing data in Firebase Security Rules | Firebase](https://firebase.google.com/docs/rules/data-validation#use_existing_data_in) 
3. [Choose a data structure  |  Firebase](https://firebase.google.com/docs/firestore/manage-data/structure-data)

### Notes on notation  

As an example, we currently we have a collection called `users` and each user has a document in that collection that stores their displayName, email, etc. 

The name of the document is their Firebase User Id.  

The notation we are using comes from the Firebase documentation, where referring to a user's document is done with: `/users/{userId}`.  

### Constraints & Limitations 

Some limitations of the Firestore are: 
- collections can only contain documents, no raw values and no other collections 
