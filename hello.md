```
$ brew install postgres
$ createuser -s postgres
$ postgres -D /usr/local/var/postgres
```

```
$ mix archive.install https://github.com/phoenixframework/archives/raw/master/phoenix_new.ez
$ mix phoenix.new hello_phoenix
cd hello_phoenix
$ mix ecto.create
$ mix phoenix.server
```

* config/dev.exs
```elixir
config :hello_phoenix, HelloPhoenix.Endpoint,
  http: [port: 5000],
...
```
* web/templates/page/index.html.eex
```
<form action="<%= page_path(@conn, :create) %>" method="post">
    <input type="text" name="_csrf_token" value="<%= get_csrf_token() %>">
    <button type="submit" class="btn btn-primary">Save</button>
</form>
```

* web/templates/page/create.html.eex

* web/controllers/page_controller.ex
```elixir
defmodule HelloPhoenix.PageController do
  require IEx
  use HelloPhoenix.Web, :controller

  def index(conn, _params) do
IEx.pry
    render conn, "index.html"
  end

  def create(conn, _params) do
    render conn, "create.html"
  end
end
```

* web/router.ex
```elixir
  scope "/", HelloPhoenix do
    pipe_through :browser # Use the default browser stack

    post "/post", PageController, :create ###
    get "/", PageController, :index
  end
```

```sh
hello_phoenix $ iex -S mix phoenix.server


Request to pry #PID<0.352.0> at web/controllers/page_controller.ex:6
      def index(conn, _params) do
    IEx.pry
        render conn, "index.html"
      end

Allow? [Yn] Y

pry(1)> conn
%Plug.Conn{adapter: {Plug.Adapters.Cowboy.Conn, :...}, assigns: %{},
...

pry(2)> respawn()
```

```
λ ~ iex
Erlang/OTP 19 [erts-8.0.2] [source] [64-bit] [smp:4:4] [async-threads:10] [hipe] [kernel-poll:false] [dtrace]

Interactive Elixir (1.3.2) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> Enum.at([1,2,3], 2)
3
```


* test/runtests.jl : test using Julia (http://julialang.org)
```julia
import Requests: URI, text, statuscode
using Base.Test

resp1 = Requests.get(URI("http://localhost:5000/"))
cookies = resp1.cookies
key = first(keys(resp1.cookies))
cookie = cookies[key]
@test cookie.name == key

#Dict("_hello_phoenix_key"=>Cookie(_hello_phoenix_key, SFMyNTY.g3QAAAABbQAAAAtfY3NyZl90b2tlbm0AAAAYRXRhdHFJQW9uaDhkRFEvNTFodk5iQT09.rXEYQs9WKy8OISnrGksTUCN8dD8xlPKNFLqbVt5SsDY, 2 attributes))
#Dict("HttpOnly"=>"","path"=>"/")

resp5 = Requests.post(URI("http://localhost:5000/post"), cookies=resp1.cookies, data=Dict("_csrf_token"=>""))
@test 403 == statuscode(resp5)
@test isempty(resp5.cookies)

resp2 = Requests.post(URI("http://localhost:5000/post"), cookies=resp1.cookies, data=Dict("_csrf_token"=>token))
@test 200 == statuscode(resp2)
@test isempty(resp2.cookies)

resp3 = Requests.post(URI("http://localhost:5000/post"), cookies=resp1.cookies, data=Dict("_csrf_token"=>token))
@test isempty(resp2.cookies)
@test 200 == statuscode(resp3)
```