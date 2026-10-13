# Novice Setup Guide

This guide walks you through setting up Huginn for development on Linux or macOS, for people who are new to Ruby.  If you only want to run Huginn, use the [Docker image](https://github.com/huginn/huginn#try-it-with-docker) instead; it needs none of these steps.

On Windows, use [WSL](https://learn.microsoft.com/windows/wsl/install) or a Linux virtual machine and follow the Linux instructions.

## Step 1 - Install build tools and libraries

Ruby and several gems are compiled from source, so you need a compiler and some libraries.

On Debian or Ubuntu:

```shell
sudo apt-get install -y build-essential git curl libssl-dev libyaml-dev zlib1g-dev libffi-dev libreadline-dev pkg-config
```

On macOS, install the Xcode command line tools with `xcode-select --install`, then install [Homebrew](https://brew.sh/) and run `brew install libyaml openssl`.

## Step 2 - Clone the repository

```shell
git clone https://github.com/huginn/huginn.git
cd huginn
```

If you plan to send pull requests, fork the repository on GitHub first and clone your fork instead.

## Step 3 - Install Ruby

The Ruby version Huginn uses is listed in `mise.toml`.  The easiest way to install it is [mise](https://mise.jdx.dev/), which reads that file:

```shell
mise install
```

Other version managers such as [rbenv](https://github.com/rbenv/rbenv) work too; install the version from `mise.toml`.  Do not use the Ruby that came with your operating system, which is usually too old.

[Bundler](https://bundler.io/), the Ruby dependency manager, comes with Ruby.

## Step 4 - Install Node.js

Huginn loads some frontend libraries, such as Font Awesome, from npm.  Install a current LTS release of [Node.js](https://nodejs.org/), for example with `mise use node@lts` or your package manager.

## Step 5 - Install a database

Huginn needs MySQL or PostgreSQL.  Install the server and the client development library, which the database gem is compiled against.

For MySQL on Debian or Ubuntu:

```shell
sudo apt-get install -y default-mysql-server default-libmysqlclient-dev
```

For PostgreSQL on Debian or Ubuntu:

```shell
sudo apt-get install -y postgresql libpq-dev
```

On macOS, use `brew install mysql` or `brew install postgresql`, and start it with `brew services start`.

Then create a database user for Huginn that can create its databases (`huginn_development` and `huginn_test`).  Replace `your-password` with a password of your choice.

For MySQL:

```shell
sudo mysql -e "CREATE USER 'huginn'@'localhost' IDENTIFIED BY 'your-password'; GRANT ALL PRIVILEGES ON \`huginn\\_%\`.* TO 'huginn'@'localhost';"
```

For PostgreSQL:

```shell
sudo -u postgres createuser --createdb --pwprompt huginn
```

## Step 6 - Configure and install dependencies

```shell
cp .env.example .env
bundle install
npm install
```

Generate a secret key with `bundle exec rake secret`, and paste it into `.env`:

```shell
APP_SECRET_TOKEN=<new value here>
```

Set the database user you created:

```shell
DATABASE_USERNAME=huginn
DATABASE_PASSWORD=your-password
```

For PostgreSQL, also set `DATABASE_ADAPTER=postgresql` and `DATABASE_HOST=localhost`.

## Step 7 - Create the database and start Huginn

```shell
bundle exec rake db:create db:migrate db:seed
bundle exec foreman start
```

Open http://localhost:3000/ and log in as `admin` with the password printed by `rake db:seed`.

From here on, the [Local development](https://github.com/huginn/huginn#local-development) section of the README and [CONTRIBUTING.md](https://github.com/huginn/huginn/blob/master/CONTRIBUTING.md) will guide you.

## Troubleshooting

### The `mysql2` or `pg` gem fails to build

`bundle install` fails with `Failed to build gem native extension` when the database client library is missing.  Install `default-libmysqlclient-dev` (MySQL) or `libpq-dev` (PostgreSQL) as shown in step 5, and run `bundle install` again.

### Ruby fails to build

Make sure the libraries in step 1 are installed, then run `mise install` again.  On macOS, check that Homebrew's `openssl` and `libyaml` are installed.
