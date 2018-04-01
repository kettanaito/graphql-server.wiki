# Creating new type

* [Type definition](#type-definition)
* [Resolvers](#resolvers)
* [Controller](#controller)
* [Exporting](#exporting)
* [Extending a schema](#extending-a-schema)

## Type definition
A good place to start when adding a new type to the schema is providing the *type definition*.

Let's create a new `User` type as an example. First, we would declare its type using GraphQL schema language:

```gql
# schema/types/User/User.gql
type User {
  id: ID!
  firstName: String
  lastName: String
  posts: [Post]
}
```

### Extending root types
Sometimes types may extend the logic of root Query/Mutation types, adding new root queries or mutations to the schema. For that we can use an `extend` operator as follows:

```gql
# schema/types/User/User.gql
type User {
  id: ID!
  firstName: String
  lastName: String
  posts: [Post]
}

extend type Query {
  # Query user by ID
  user(id: ID!): User
}
```

## Resolvers
We need to tell GraphQL how to resolve the created type and/or its fields. First, we are going to resolve the `user` query on the root Query type:

```js
// schema/types/User/User.resolvers.js
export default {
  Query: {
    user(root, args, context) {
      return context.UserController.getById(args.id)
    }
  }
}
```

> Note that resolvers for type-specific queries, although root level ones, are declared under the respective type directory. This makes it easier to navigate through different types.

### Inter-type resolvers
Notice how the `posts` field of type `User` resolves into an array of `Post` types, according to our User type definition. To satisfy the latter let's add the respective resolver function for `posts` field on the `User` type:

```js
// schema/types/User/User.resolvers.js
export default {
  Query: { ... },
  User: {
    posts(root, args, context) {
      return context.PostController.geyByAuthorId(root.id)
    }
  }
}
```

## Controller
Controller represents a data fetching layer, responsible for all data manipulations related to the type. Instead of handing the fetching logic within the resolver function, controller bears various repetitive behaviors (such as caching, requests batching), reducing the amount of code in both resolvers and controllers.

Whenever a type added in the schema has a controller, it is being automatically exposed via resolver's `context` argument, making any controller accessible in any resolver function (not necessarily in that type resolvers).

```js
// schema/types/User/User.controller.js
import { Controller } from '@classes'

export default class UserController extends Controller {
  // All methods in this controller will operate with a single endpoint,
  // therefore let's create it on the class context.
  endpointUrl = 'https://backend.dev/user'

  // A method responsible for getting a user by its ID.
  // This method is going to be referenced from within the resolver functions.
  getById({ id }) {
    // Construct request params
    const params = {
      url: this.endpointUrl,
      query: {
        id
      }
    }

    // Perform a request
    this.request(params)
  }
}
```

A controller must declare everything related to the data requests explicitly (endpoint urls, request params, etc.). This way controller doesn't care of the source of the data, as well as the requests' nature, but grants consistent data caching and batching under the hood.

## Exporting
Our server architecture is type-centric. That implies that each type is exposed as a single entity, which describes the type's definition, resolvers and controller.

To manipulate the type in that way we need to export it properly. We are going to use an approach called *barrelling* or *socketing*.

```js
// schema/types/User/index.js
export types from './User.types'
export resolvers from './User.resolvers'
export controller from './User.controller'
```

> You can use `babel-plugin-transform-export-exntesions` to export modules without explicitly importing them.

## Extending a schema
Once the type is ready we can include it in the schema:

```js
import { GraphQLSchema } from '@classes'
import User from './types/User';

export default new GraphQLSchema({
  types: {
    User
  }
})
```