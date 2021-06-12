<img src="https://i.imgur.com/FwUmmHd.png" width="800px" height="auto" alt="This server works with frontend and backend. Frontend is called sonolus-uploader. Backend is called sonolus-uploader-core. Frontend uses nuxt.js, firebase storage, and firebase authorization. Backend uses golang, firebase firestore, and firebase authorization.">

## Frontend - sonolus-uploader
Framework: Nuxt.js SPA<br>
Depends: Firebase storage, Firebase Authentication, sonolus-uploader-core<br>
Hosting: Firebase hosting (or vercel, fastly, github pages anything)<br>
Target: laptop users (since sonolus contents are hard to make at smartphone now)

## Backend - sonolus-uploader-core
Framework: net/http openapi-generator-cli build<br>
Depends: Firebase firestore, Firebase Authentication<br>
Hosting: Selfhosted (or GAE, AWS, Azure, Oracle free instances)<br>
Target: sonolus players, and laptop users (since access firestore from browser made confusion on coding)