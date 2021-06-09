# Endpoints
This api has endpoint like below.
We referred [sonolus official wiki](https://github.com/NonSpicyBurrito/sonolus-wiki/wiki/Server), and extended for making more useful.

### General endpoint
All public contents are receivable from top level list endpoint.
When user upload new content, also use these endpoints.
- /info
  - GET /
- /backgrounds
  - GET /list
  - POST PATCH GET /<backgroundName>
- /effects
  - GET /list
  - POST PATCH GET /<effectName>
- /engines
  - GET /list
  - POST PATCH GET /<engineName>
- /levels
  - GET /list
  - POST PATCH GET /<levelName>
- /particles
  - GET /list
  - POST PATCH GET /<particleName>
- /skins
  - GET /list
  - POST PATCH GET /<skinName>
- /users
  - GET /list
  - PATCH GET /<userName>

### Testing endpoint
This api has feature for testing, before user make their generated content public.
This testId is defined in user data, and changeable anytime.
NOTE: /<content>/<contentName> must exists, sonolus uses inputted server address as top directory.

- /tests/<testId>
  - /info
    - GET /
  - /backgrounds
    - GET /list
    - GET /<backgroundName>
  - /effects
    - GET /list
    - GET /<effectName>
  - /engines
    - GET /list
    - GET /<engineName>
  - /levels
    - GET /list
    - GET /<levelName>
  - /particles
    - GET /list
    - GET /<particleName>
  - /skins
    - GET /list
    - GET /<skinName>

### User separated endpoint
This api has feature for filter content.
This endpoint filter the contents by specified userId.
It just filter contents and no other differences from general endpoint.
NOTE: /<content>/<contentName> must exists, sonolus uses inputted server address as top directory.

- /users/<userId>
  - /info
    - GET /
  - /backgrounds
    - GET /list
    - GET /<backgroundName>
  - /effects
    - GET /list
    - GET /<effectName>
  - /engines
    - GET /list
    - GET /<engineName>
  - /levels
    - GET /list
    - GET /<levelName>
  - /particles
    - GET /list
    - GET /<particleName>
  - /skins
    - GET /list
    - GET /<skinName>