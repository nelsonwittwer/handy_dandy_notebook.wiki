# IEX

That handy dandy console thing.

This runs elixir and all deps.
```elixir
iex -S mix
```

## Recompile FTW
` r(IslandsEngine.Coordinate) ` will recompile the `IslandsEngine.Coordinate` module and picks up any changes we added. Hey wow.

## Inspect
If you ever want to know the data type of a variable, just use the handy tool `i`

```elixir
i response
```
```
Data type
  Tuple
Reference modules
  Tuple
Implemented protocols
  Poison.Encoder, Inspect, Phoenix.HTML.Safe, Phoenix.Param, Plug.Exception, Ecto.DataType, IEx.Info, Poison.Decoder, Ecto.Queryable
```

## Debugging
```elixir
require IEx;

defModule Foo do
  def foo do
    IEx.pry
  end
end
```
