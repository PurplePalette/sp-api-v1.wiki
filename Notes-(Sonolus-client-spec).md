## What
This page is my note that I thought "why sonolus client do this?!"<br>
As first must I say, this page not means criticism, just make the spec known.

### Page param of /list request
The request from sonolus client to `/list` endpoint starts with page number `0`<br>
I think start page with `1` is more human friendly.

### Engine of level content
Probably you thought engine of level struct is just resource locator.<br>
But actually not it. [According to official wiki](https://github.com/NonSpicyBurrito/sonolus-wiki/wiki/Server#level-list), all levels has entire engine struct.<br>
Hmm, I want it uses resource locator, it makes more easy to write server.

### Description of contents
The content description is not embedded per content.<br>
[According to official wiki](https://github.com/NonSpicyBurrito/sonolus-wiki/wiki/Server#level-info), The description depends on `description` tag in response struct.<br>
I first thought like below.<br>
`{item:{... description:'test'}, recommend:[]}`<br>
But it actually like below.<br>
`{item:{}, description:'test', recommend:[]}`<br>
You need to parse description if description field exists in content model for database.<br>

### Not following redirect
If you separate endpoints like `/tests/<testId>/levels` or `/users/<userId>levels`, you 'll want to redirect the requests to top level `/levels`.
But unfortunately, this client not support it. It justs raise error dialog if you respond with HTTP 301 or 302 redirects.