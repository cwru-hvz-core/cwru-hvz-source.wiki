A quick setup document. Not necessarily complete yet.

-1) Dependencies: `gcc git libxml2-devel libxslt-devel postgresql-devel`. So you can probably do a `sudo yum install gcc git libxml2-devel libxslt-devel postgresql-devel` or apt-get.

0) Install rvm. Then run the following commands (note, you might need to install a version of ruby first..?):

    rvm package install openssl
    rvm package install zlib
    rvm install 1.9.2-p180 --with-zlib-dir=$rvm_path/usr --with-openssl-dir=$HOME/.rvm/usr


1) Get Postgresql running locally.

1.0) Create the users and stuff for the site:

    postgres=# create user hvz_production with password '[pw]';
    CREATE ROLE
    postgres=# [create the database]
    postgres=# [grant all privileges on database to user]


1.1) Configure postgresql so you can log in with the users you just created.Note: For me, this was an excruciating experience. The trick was to edit /var/lib/pgsql/data/pg_hba.conf to make it look like this: 

    local   all         postgres                          ident
    local   all         all                               md5
    # IPv4 local connections:
    host    all         all         127.0.0.1/32          md5

1.2) `service postgresql restart`

2) Set up config/database.yml to point to Postgresql.

    development:  
       adapter: postgresql
       host: localhost  
       port: 5432
       username: [postgres username]
       password: [postgres password]
       database: [postgres database]

    [copy similar format for test and production databases as well]

4) gem install bundler

5) Pull down the code from here, and get into the directory which contains "Gemfile"

6) bundle install

7) Run `rake db:schema:load` to load an empty schema, or `rake db:setup` to load the schema and seed the database with an initial game. See `db/seeds/development.rb` for the seed information. 

