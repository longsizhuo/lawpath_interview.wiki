# Tech stack:

`Next.js`, `shadcn\ui`, `Apollo Client/Server`, `Zod`, `GraphQL`.

## Why `shadcn`
It is lightweight, no additional installation packages are required, you only need to run the add command to add static files, and there is no need for contributors to run more complex operations.

## Why we have seperate Apollo Client and Server?

- Apollo Client is responsible for handling GraphQL requests from the frontend.
- Apollo Server acts as a GraphQL proxy that fetches data from external sources (e.g., the Australia Post API).
- This separation ensures that:
  - The frontend (Next.js + Apollo Client) remains independent of the backend logic.
  - The backend (Apollo Server) handles data fetching, validation, and transformation before sending it to the client.

## How GraphQL works?

```graphql
// GraphQL Query
const VALIDATE_ADDRESS = gql`
  query ValidateAddress($suburb: String!, $postcode: Int!, $state: String) {
    validateAddress(suburb: $suburb, postcode: $postcode, state: $state) {
      id
      location
      postcode
      state
      category
      latitude
      longitude
    }
  }
`;
```
This query needs 3 variables(suburb, postcode, state(optional)), and returns 7 elements.

