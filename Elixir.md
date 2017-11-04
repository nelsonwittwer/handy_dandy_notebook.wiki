# Elixir Learnings

## Foundations
- [Structs](https://github.com/nelsonwittwer/handy_dandy_notebook/wiki/Structs)
- [IEX](https://github.com/nelsonwittwer/handy_dandy_notebook/wiki/IEX)
- [Agents](https://github.com/nelsonwittwer/handy_dandy_notebook/wiki/Agents)
- [Guard Clauses](https://github.com/nelsonwittwer/handy_dandy_notebook/wiki/Guard-Clauses)
- [Map](https://github.com/nelsonwittwer/handy_dandy_notebook/wiki/Elixir-Map)
- [Comprehensions](https://github.com/nelsonwittwer/handy_dandy_notebook/wiki/Comprehensions)
- [Capture Operator](https://github.com/nelsonwittwer/handy_dandy_notebook/wiki/Elixir-Capture-Operator)

### Basics

#### Importing Modules

By default, you will need to fully say what module houses the method you are hoping to use. For instance:

```elixir
defmodule FooBar do
  def hello do
    puts IO.puts "world!"
  end
end
```

Here we have to say `IO.puts`. If we wanted to use use `puts "world"`, we could do so first my importing the IO module.

```elixir
defmodule FooBar do
  import IO
  def hello do
    puts puts "world!"
  end
end
```

If you don't want to bring in every method of IO, you could specify the functions and/or airty of the method. For instance, this will only import puts /1:


```elixir
defmodule FooBar do
  import IO, only: [puts: 1]
  def hello do
    puts puts "world!"
  end
end
```

#### Importing Macros

Importing macros are pretty straight forward, just throw down a require:

```
require IEx;
```

