The great persistence layer of Elixir / Phoenix.

## Schema

Ecto schemas are responsible for mapping Elixir values to external data sources, as well as mapping external data back into Elixir data-structures. To be thought of like the model layer of Rails.

```elixir
mix phx.gen.schema User users name:string email:string \
bio:string number_of_pets:integer
```
I love how you pass in the Schema name and it has a separate field for its corresponding table. No magic. Neat-o.

### Changesets
Changesets define a pipeline of transformations our data needs to undergo before it will be ready for our application to use. These transformations might include type-casting, user input validation, and filtering out any extraneous parameters. Often times, we’ll use changesets to validate user input before writing it to the database.

