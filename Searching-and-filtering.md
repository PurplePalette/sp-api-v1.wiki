This api's `/list` endpoint has feature for filter and sort.
When input the special keywords on keyword field at sonolus search makes this magic.
Here is the list of them.

## Sort
**sort:sortKey**
 - Sort the response by specified key
### SupportedKeys
- createdTime
  - created time of the content
  - alias: c
- updatedTime
  - updated time of the content
  - alias: u
- name
  - id of the content
  - alias: n title
#### For levels only
- notes (not yet implemented)
  - notes count of the level
  - alias: n
- difficulty
  - the rating of the level
  - alias: d rating

## Order
**order:orderKey**
### SupportedKeys
- ASC
  - order the result A to Z
  - alias a
- DESC
  - order the result Z to A
  - alias d

## Filter
**user:userId**
 - Only show specified user's content
#### For levels only
- **diffuculty:a-b**
  - Only show the level rating in specified range
  - a, a-, a-b, -b, are supported
    - just the rating is a
    - bigger than a
    - bigger than a and lower than b
    - lower than b
- **genre:genreName**
  - Only show the level set as specified genre
  - supportedGenres
    - all
    - general
    - jpop
    - anime
    - vocaloid

## Example
`Day dream cafe difficulty:1-10 sort:difficulty genre:anime` 
`Day dream cafe d:1-10 s:d g:a`
 - Search the content named `Day dream cafe`
 - Filter the content difficuly between 1 to 10
 - Sorts the result by difficulty
 - Order is desc(Big to small)