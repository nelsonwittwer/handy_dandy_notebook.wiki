The great persistence layer of Elixir / Phoenix.

## Schema

Ecto schemas are responsible for mapping Elixir values to external data sources, as well as mapping external data back into Elixir data-structures. To be thought of like the model layer of Rails.

Ecto is broken into 4 different components:

- Ecto.Repo. Defines repositories that are wrappers around a data store. Using it, we can insert, create, delete, and query a repo. An adapter and credentials are required to communicate with the database.
- Ecto.Schema. Schemas are used to map any data source into an Elixir struct.
- Ecto.Changeset. Changesets provide a way for developers to filter and cast external parameters, as well as a mechanism to track and validate changes before they are applied to data.
- Ecto.Query. Provides a DSL-like SQL query for retrieving information from a repository. Queries in Ecto are secure, avoiding common problems like SQL Injection, while still being composable, allowing developers to build queries piece by piece instead of all at once.

### Repo

File that connects you to your app to your app's database.

### Schema

Kind of like a Ruby model, the schema is a file that defines the struct that maps to the database table.

```elixir
mix phx.gen.schema User users name:string email:string \
bio:string number_of_pets:integer
```
I love how you pass in the Schema name and it has a separate field for its corresponding table. No magic. Neat-o.

### Changesets

Changesets define a pipeline of transformations our data needs to undergo before it will be ready for our application to use. These transformations might include type-casting, user input validation, and filtering out any extraneous parameters. Often times, we’ll use changesets to validate user input before writing it to the database.

