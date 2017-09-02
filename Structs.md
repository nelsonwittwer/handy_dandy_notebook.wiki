# Structs

Structs are extensions built on top of [maps](https://github.com/nelsonwittwer/handy_dandy_notebook/wiki/elixir-map) that provide compile-time checks and default values.


```elixir
defmodule IslandsEngine.Coordinate do
  defstruct in_island: :none, guessed?: false
  alias IslandsEngine.Coordinate
end

iex -S mix

%Coordinate{}
%IslandsEngine.Coordinate{guessed?: false, in_island: :none}
```
To create a struct, you must use `%` and the name of the struct. (This is also how you create maps, turns out Structs are maps with predefined keys).

To access values of structs, use dot notation.

```elixir
  coord = %Coordinate{}
  coord.guessed?
  false
```

## Updating values of structs

This is functional programming, stupid. If you want to update values, you need to create new variables. `Map.put/3` is how you would practically update those values, but under the hood it would create a new struct and set those values.

```elixir
iex> coord = Map.put(coord, :guessed?, true)
coord.guessed?
true
```