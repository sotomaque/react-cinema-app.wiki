### Firebase

## Cloud Function
- React Cinema is configured to use firebase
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