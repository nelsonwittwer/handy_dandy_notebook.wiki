`&` is the capture operator in Elixir, it is used to capture and create anonymous functions.

Let’s first talk about capturing function. Capture means `&` can turn a function into an anonymous functions which can be passed as arguments to other function or be bound to a variable.

## Capture Functions

The `&` can capture two types of functions:

1. Function with given name and arity from a module
2. Local function

### Function with given name and arity from a module
The notation is: `&(module_name.function_name/arity`), e.g.

```elixir
speak = &(IO.puts/1)
speak.("hello")  # hello
```

We capture puts function from IO module and bind it with a local name speak.

### local function

```elixir
defmodule Issues.TableFormatter do
  def put_in_columns(data_by_columns, format) do
     Enum.each(data_by_columns, &put_in_one_row/1)
  end

  def put_in_one_row(fields) do
     # Do some things...
  end
end
```
