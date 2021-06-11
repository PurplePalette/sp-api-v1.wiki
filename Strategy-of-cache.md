## Powerful cache
This api has in-memory caching feature.
The cache has search and filter feature useable for firestore data.

## But firestore already supports them
Just using firestore directly had problems like below.
 - It was easy to get free tier limit
 - Searching and filtering with multiple fields was not worked as we imagined
These are the reason why using cache.

## How you prevent desync?
### onServerStart
This api get whole data from firestore.
Cache is in-memory and don't read any file.

### onUpdate
This api uses `onSnapShot` method and listen firestore change.
When firestore data updated, cache will also updated.

### onEnd
All data change methods changes firestore before response.
And this api don't need to save anything.