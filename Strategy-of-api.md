## Powerful cache
This api has in-memory caching.
The cache can search and filteres stores data.

## But firestore supports them?
This api uses firestore. But just using firestore directly had problems like below.
 - It was easy to get free tier limit
 - Searching and filtering with multiple fields was not worked as we imagined
These are the reason using cache.

## How about desync from firestore?
### onServerStart
This api get whole data from firestore.
Cache is in-memory and don't read any file.

### onUpdate
This api uses `onSnapShot` method and listen firestore change.
When firestore data updated, cache will also updated.