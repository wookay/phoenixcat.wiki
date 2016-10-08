```
$ brew install postgres
$ createuser -s postgres
$ postgres -D /usr/local/var/postgres
```

```
mix archive.install https://github.com/phoenixframework/archives/raw/master/phoenix_new.ez
mix phoenix.new hello_phoenix
cd hello_phoenix
$ mix ecto.create
$ mix phoenix.server
```