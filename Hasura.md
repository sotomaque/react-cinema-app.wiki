### Hasura

## Cloud Function
- with the custom claims configuration managed by firebase, any new successfully authenticated user on firebase will create a user in the Hasura managed PostgreSQL table



----------------------------------------------------------------------------------------------------------------------------------------------

## Client
- `app/gql/client`
- connects to our cloud-hosted Hasura instance (which references a PostgreSQL table hosted on AWS)
- define WSS / HTTPS uri (envs)
- pass Hasura admin secret (env)

----------------------------------------------------------------------------------------------------------------------------------------------

## Apollo Provider
- `app/src/index.js`
- We provide our previously defined client (from `app/gql/client`) to our application through an Apollo Provider which we wrap our entire application with.