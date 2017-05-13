Follow these steps to install a local copy of CWRU HvZ Source for development.

*Done this before? See to our [quick setup]().*

*Note: This is currently (13 May 2017) in the process of being reviewed and re-written for clarity and correctness.*

## Prerequisites
To develop for CWRU HvZ Source, a number of prerequesite software packages must be installed on your system. To install these dependencies, I recommend using a package manager. Installation has been tested on the following platforms and package managers:

* Ubuntu: `apt-get`
* macOS: `homebrew`

Once your package manager is installed:

1. Install the following dependencies if they are not already installed:
  * `gcc`, the GNU C Compiler
  * `git`, our version control system of choice
  * `libxml2-devel`
  * `libxslt-devel`
  * `postgresql-devel`
2. Install `rvm`, the Ruby enVironment Manager. RVM manages Ruby application environments, allowing you to use specific versions of Ruby and any dependencies for your project.
3. Run the following commands (note, you might need to install a version of ruby first..?):
	1. `rvm package install openssl`
	2. `rvm package install zlib`
	3. `rvm install 1.9.2-p180 --with-zlib-dir=$rvm_path/usr --with-openssl-dir=$HOME/.rvm/usr`

## Project Setup
### Configure Postgres
1. Create the users and stuff for the site:

    ```
    postgres=# create user hvz_production with password '[pw]';
    CREATE ROLE
    postgres=# [create the database]
    postgres=# [grant all privileges on database to user]
    ```


2.  Configure postgresql so you can log in with the users you just created. Note: For me, this was an excruciating experience. The trick was to edit /var/lib/pgsql/data/pg_hba.conf to make it look like this:

	```
    local   all         postgres                          ident
    local   all         all                               md5
    # IPv4 local connections:
    host    all         all         127.0.0.1/32          md5```

3. Run `service postgresql restart`

4. Set up config/database.yml to point to Postgresql.

	```
    development:
       adapter: postgresql
       host: localhost
       port: 5432
       username: [postgres username]
       password: [postgres password]
       database: [postgres database]
   ```

    [copy similar format for test and production databases as well]

### Install cwru-hvz-source
1. Run `gem install bundler` to install Bundler.

2. Pull down the code from here, and get into the directory which contains "Gemfile"

3. `bundle install`

4. Run `rake db:schema:load` to load an empty schema, or `rake db:setup` to load the schema and seed the database with an initial game. See `db/seeds/development.rb` for the seed information.

