Guard clauses are use to better access the correct function based on argument conditions. This bubbles conditional logic up to the function level instead of inside your functions. Awesome because it prevents nesting inside nesting.

```elixir
defmodule Guard do                                                                                                             
  def first(list) when length(list) == 0, do: nil                                                                                         
  def first([head | _ ]), do: head
end
```

```elixir                                                                                                                                                                                                                                                                             defmodule Sample.Calendar do                                                                                                              
  def is_leap_year(year) when rem(year, 400) == 0, do: true                                                                               
  def is_leap_year(year) when rem(year, 100) == 0, do: false                                                                              
  def is_leap_year(year) when rem(year, 4) == 0, do: true                                                                                 
  def is_leap_year(year), do: false                                                                                                     end   
```     

## Available Operators
- comparison (==, !=, !==, ===, >, <, >=, <=)
- boolean (and, or, not)
- arithmetic (+, -, *, / )
- binary concatenation operator (<>)
- the in operator (as long as the right side is a range or a list
- type check functions (is_atom/1, is_float/1, is_function/1, etc)
- bunch of other functions (abs(function), lenght(list), tuple_size, etc)                                                                                                                          