This api extends official api spec, and add some new concepts.
I write the concepts to here.

### User / UserID
It came from firebase authorization.
Since firebase authorization can't add new field (like testID) directly,
I made `users` collection to firestore and stores settings of user to there.
User can not change userID and the ID will be used permanently.

### Admin
It can be set by changing the user's field named `isAdmin` of `users` collection at firestore.
But the admin has no any special feature for now. Just reserved for future extends.

### testID
It can be set by changing the user's field named `testID` of `users` collection at firestore.
The id is changeable anytime and used for check uploaded content before publish.
Since sonolus client don't have any authorization feature, anyone can access to testing state contents if shareing testID.
But... it is more fun, doesn't it?

### levelName engineName particleName...
It named `name` but actually I used it as unique id.
And it can only contains alphabets and numbers.
User can still use non-alphabets characters to `title`.

### sweet-potato / potato
sweet-potato is our website name for publish sonolus content easily.
potato is generated server stub of this api, and abbreviation of sweet-potato.
#### Why it named so?
Our team name includes purple, and I chose purple related thing to project name.