Plugs are a means of transforming a connection. This feels like a MiddleWare to me. It's method signature is simple: a connection and options.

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

## Controller Workflow

If you want to insert a plug into a controller, it's as simple as this:

```elixir
defmodule App.UserController do
  alias App.User
  use App.Web, :controller 
  plug :authenticate
end
```

Now `current_user` will be assigned for your use and pleasure.
```