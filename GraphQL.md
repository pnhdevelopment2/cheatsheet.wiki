- A query language
- Explains it nicely: https://www.youtube.com/watch?v=bUD6ERbcXrQ

GraphQL is a query language for your API, and a server-side runtime for executing queries by using a type system you define for your data. GraphQL isn't tied to any specific database or storage engine and is instead backed by your existing code and data.

A GraphQL service is created by defining types and fields on those types, then providing functions for each field on each type

Once a GraphQL service is running (typically at a URL on a web service), it can be sent GraphQL queries to validate and execute. A received query is first checked to ensure it only refers to the types and fields defined, then runs the provided functions to produce a result

{ hero { name } }

{ "data": { "hero": { "name": "R2-D2" } } }

You can see immediately that the query has exactly the same shape as the result. This is essential to GraphQL, because you always get back what you expect, and the server knows exactly what fields the client is asking for.

In the previous example, we just asked for the name of our hero which returned a String, but fields can also refer to Objects. In that case, you can make a sub-selection of fields for that object. GraphQL queries can traverse related objects and their fields, letting clients fetch lots of related data in one request, instead of making several roundtrips as one would need in a classic REST architecture.

{ hero { name # Queries can have comments! friends { name } } }

{ human(id: "1000") { name height } }

Since the result object fields match the name of the field in the query but don't include arguments, you can't directly query for the same field with different arguments. That's why you need aliases - they let you rename the result of a field to anything you want.

{ empireHero: hero(episode: EMPIRE) { name } jediHero: hero(episode: JEDI) { name } }

In the above example, the two hero fields would have conflicted, but since we can alias them to different names, we can get both results in one request.

Mutations Most discussions of GraphQL focus on data fetching, but any complete data platform needs a way to modify server-side data as well.

Schemas and Types

GraphQL has its own type system that’s used to define the schema of an API. The syntax for writing schemas is called Schema Definition Language (SDL).

Here is an example how we can use the SDL to define a simple type called Person:

type Person { name: String! age: Int! } This type has two fields, they’re called name and age and are respectively of type String and Int. The ! following the type means that this field is required.

It’s also possible to express relationships between types. In the example of a blogging application, a Person could be associated with a Post:

type Post { title: String! author: Person! }

the other end of the relationship needs to be placed on the Person type:

type Person { name: String! age: Int! posts: [Post!]! }

Note that we just created a one-to-many-relationship between Person and Post since the posts field on Person is actually an array of posts.

n GraphQL, each field can have zero or more arguments if that’s specified in the schema. For example, the allPersons field could have a last parameter to only return up to a specific number of persons. Here’s what a corresponding query would look like:

{ allPersons(last: 2) { name } }

Next to requesting information from a server, the majority of applications also need some way of making changes to the data that’s currently stored in the backend. With GraphQL, these changes are made using so-called mutations. There generally are three kinds of mutations:

creating new data updating existing data deleting existing data Mutations follow the same syntactical structure as queries, but they always need to start with the mutation keyword. Here’s an example for how we might create a new Person:

mutation { createPerson(name: "Bob", age: 36) { name age } }

Now, when a new Person is created, you could directly ask for the id in the payload of the mutation, since that is information that wasn’t available on the client beforehand:

mutation { createPerson(name: "Alice", age: 36) { id } }

## Apollo

We suggest putting the ApolloProvider somewhere high in your app, above any places where you need to access GraphQL data. For example, it could be outside of your root route component if you're using React Router.

Query is a React component exported from react-apollo that uses the render prop pattern to share GraphQL data with your UI.

Apollo Client tracks error and loading state for you, which will be reflected in the loading and error properties. Apollo Client automatically caches this data when it comes back from the server, so you won't see a loading indicator if you run the same query twice.

const GET_DOGS = gql{ dogs { id breed } };

const Dogs = ({ onDogSelected }) => ( {({ loading, error, data }) => { if (loading) return "Loading..."; if (error) return Error! ${error.message};

  return (
    <select name="dog" onChange={onDogSelected}>
      {data.dogs.map(dog => (
        <option key={dog.id} value={dog.breed}>
          {dog.breed}
        </option>
      ))}
    </select>
  );
}}

);

const GET_DOG_PHOTO = gqlquery Dog($breed: String!) { dog(breed: $breed) { id displayImage } };

const DogPhoto = ({ breed }) => ( <Query query={GET_DOG_PHOTO} variables={{ breed }}> {({ loading, error, data }) => { if (loading) return null; if (error) return Error! ${error};

  return (
    <img src={data.dog.displayImage} style={{ height: 100, width: 100 }} />
  );
}}

);

You'll notice there is a new configuration option on our Query component. The prop variables is an object containing the variables we want to pass to our GraphQL query. In this case, we want to pass the breed from the form into our query.

Polling can help us achieve near real-time data by causing the query to refetch on a specified interval. To implement polling, simply pass a pollInterval prop to the Query component with the interval in ms.

What if you want to reload the query in response to a user action instead of an interval? That's where the refetch function comes in! Here, we're adding a button to our DogPhoto component that will trigger a refetch when clicked. refetch takes variables, but if we don't pass in new variables, it will use the same ones from our previous query.

const DogPhoto = ({ breed }) => ( <Query query={GET_DOG_PHOTO} variables={{ breed }} skip={!breed}

{({ loading, error, data, refetch }) => {
  if (loading) return null;
  if (error) return `Error! ${error}`;

  return (
    <div>
      <img
        src={data.dog.displayImage}
        style={{ height: 100, width: 100 }}
      />
      <button onClick={() => refetch()}>Refetch!</button>
    </div>
  );
}}

);

Apollo Client can help simplify local state management in your app.

Apollo Client (>= 2.5) has built-in local state handling capabilities, that allow you to store your local data inside the Apollo cache alongside your remote data. To access your local data, just query it with GraphQL

We've learned how to manage remote data from our GraphQL server with Apollo Client, but what should we do with our local data? We want to be able to access boolean flags and device API results from multiple components in our app, but don't want to maintain a separate Redux or MobX store. Ideally, we would like the Apollo cache to be the single source of truth for all data in our client application.