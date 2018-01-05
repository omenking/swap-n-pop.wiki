##### Install Elixir, Erlang and Mix
`brew install elixir`

##### Install Hex (Package Manager)
`mix local.hex`

#### Install Phoenix
`mix archive.install https://github.com/phoenixframework/archives/raw/master/phx_new.ez`

#### Scaffold your App
`mix phoenix.new snp_server`

#### Run your Phoenix app
`cd snp_server`
`mix phoenix.server`

#### If you want Interactive Shell
`iex -S mix phoenix.server`

#### Before moving on, configure your database in config/dev.exs and run:
`mix ecto.create`

`CREATE DATABASE snp_dev`

`ALTER DATABASE name OWNER TO root`

https://blog.codeship.com/ridiculously-fast-api-authentication-with-phoenix/
https://blog.codeship.com/an-introduction-to-apis-with-phoenix/
https://gist.github.com/nikneroz/ba698a120bc037801f45328855cbdca8