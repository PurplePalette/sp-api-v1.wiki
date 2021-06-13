Fortunately, this api support firebase emulator!
After you follow these steps, you don't need to pay for development.

## Steps
- Install `firebase-cli`
- Run `firebase emulators:start` in top of this repository.
- Access `localhost:4000`.
- Go authorization tab, and add something user.
- Copy created UserUID
- Change .env or os environtment value, and add these
  - FIRESTORE_EMULATOR_HOST = "localhost:9000"
  - FIREBASE_AUTH_EMULATOR_HOST="localhost:9099"
  - TEST_UID="Paste UserUID"
- Now you can run some test methods with using firebase emulator

## Notes
- **Whole data will destoryed after shutdown emulator**
- **Emulator can not veirfy JWT token(it can't use with in-dev frontend)**
- This only works for testing, since this ignore user authorization to run test.
  - Since firebase-admin-sdk at go doesn't support to parse custom token generated in emulator(for now)