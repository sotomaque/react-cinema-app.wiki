### Firebase

## Cloud Function
- React Cinema is configured to use Firebase cloud functions which, when triggered (in this case: when we create a new user), perform some custom business logic (in this case: sets Hasura custom claims).
- Within the root of the repo, the `functions` directory houses an `index.js` file that defines a cloud function which we export (in this case `processSignUp`). 
  - within this function, we make sure we add our Hasura custom claims in order to tell Hasura this is, in fact, a valid user.
  - then we update the real-time database to notify the client and force refresh.


## 
- This cloud function is deployed using the command
```bash
# Login with Firebase
npx i firebase login
# Deploy Firebase Functions
npx i firebase deploy --only functions
```


----------------------------------------------------------------------------------------------------------------------------------------------

## Authentication
- React Cinema is configured to use Firebase Authentication services.
  - Firebase Authentications allows for a rapid, secure, and scalable authentication development process
  - Firebase Authentications also gives the end-user an experience they are already a custom to

- Within the root of the repo, the `src/auth.js` file initializes a connection to firebase using our API key.
- Here is also where we create an AuthContext which will wrap our entire app and provide basic auth functions, anywhere we would like to use them.
  - functions include:
    - `loginWithGoogle`
    - `signUpWithEmailAndPassword`
    - `loginWithEmailAndPassword`
    - `updateEmail`
    - `signOut`
    - and the object `authState` (which is "out" when logged out, and an object with user info otherwise)
