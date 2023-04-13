### Quest

In Apollo GraphQL, the `schema.js` file contains the following `Launch` type definition:

```jsx
type Launch {
  id: ID!
  site: String
  mission: Mission
  rocket: Rocket
  isBooked: Boolean!
}
```

In `resolver.js`, there is a custom resolver function defined for the `isBooked` field:

```jsx
Launch: {
  isBooked: async (launch, _, { dataSources }) =>
    dataSources.userAPI.isBookedOnLaunch({ launchId: launch.id }),
},
```
### Ans

You may be wondering why there are no resolver functions for the other attributes of the `Launch` type in the schema. 

In Apollo GraphQL, when you define a schema, you can specify resolver functions for each field in the schema. However, you don't need to write a resolver for every field. If a field doesn't have a resolver, Apollo Server automatically defines a default resolver for it. The default resolver simply returns the value of the field from the parent object.

In your example, the `isBooked` field has a custom resolver function defined in `resolver.js`. This function specifies how to fetch the value of the `isBooked` field. The other fields in the `Launch` type (`id`, `site`, `mission`, and `rocket`) don't have custom resolvers defined. This means that Apollo Server will use the default resolver for these fields.
Is there anything else you would like to know about this topic?

---
