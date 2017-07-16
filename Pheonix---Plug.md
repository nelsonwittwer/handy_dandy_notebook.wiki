Plugs are a means of transforming a connection. This feels like a middleware to me. It's method signature is simple: a connection and options.

```elixir
def module App.Auth do
  import Plug.Conn

  def init(opts)
    Keyword.fetch!(opts, :repo)
  end

  def call(conn, repo) do
    user_id = get_session(conn, :user_id)
    user    = user_id && repo.get(Rumbl.User, user_id)
    assign(conn, :current_user, user)
  end
end
```

## Router Use

To use this plug for each request, you can add it to a piepline like so:

```elixir
pipeline :browser do
  plug App.Auth, repo: App.Repo
end
```

## Controller Workflow

If you want to insert a plug into a controller, it's as simple as this:

```elixir
defmodule App.UserController do
  alias App.User
  use App.Web, :controller 
  plug :authenticate

  defp authenticate do
    # some auth
  end
end
```

This is similar to `before_filter` in the land of rails. `authenticate` will be called before each controller action.