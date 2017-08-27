The great persistence layer of Elixir / Phoenix.

## Schema

Ecto schemas are responsible for mapping Elixir values to external data sources, as well as mapping external data back into Elixir data-structures. To be thought of like the model layer of Rails.

```elixir
mix phx.gen.schema User users name:string email:string \
bio:string number_of_pets:integer
```

