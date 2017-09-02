Maps are the “go to” key-value data structure in Elixir. Maps can be created with the %{} syntax, and key-value pairs can be expressed as key => value:

```elixir
iex> %{}
%{}
iex> %{"one" => :two, 3 => "four"}
%{3 => "four", "one" => :two}
```

## Updating a Map

`Map.put(map, key, val) ` will add an individual k/v pair

`Map.merge(map1, map2) ` can add multiple k/v pairs or merge an existing map.

` %{expenses | groceries: 150, commute: 75}` will update existing keys with the `|` character. Noice little shortcut there.