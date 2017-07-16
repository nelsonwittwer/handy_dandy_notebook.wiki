## Change Set
Model layer validations are done by creating a method that looks like this on your model:

```elixir
def changeset(model, params \\ :empty) do
  model
  |> cast(params, ~w(name username), [])
  |> validate_length(:username, min: 1, max: 20)
end
```

### Cast
The cast method will perform required field presence check of all all fields in the array of the second argument. The third argument is an array of optional fields that will be manipulated during the call.

[Docs](https://hexdocs.pm/ecto/Ecto.Changeset.html#cast/3)

### Validate Length
Obvi, this checks length of your method.