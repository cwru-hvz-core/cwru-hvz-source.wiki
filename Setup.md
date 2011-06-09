A quick setup document.

1) Get Postgresql running locally. (Note: Install the postgresql-devel package too or you won't be able to build the pg rubygem in step 5) 
1.1) Note: For me, this was an excruciating experience. The trick was to edit /var/lib/pgsql/data/pg_hba.conf to make it look like this: 

    local   all         postgres                          ident
    local   all         all                               md5
    # IPv4 local connections:
    host    all         all         127.0.0.1/32          md5


2) Set up config/database.yml to point to Postgresql.

    development:  adapter: postgresql
       host: localhost  
       port: 5432
       username: [postgres username]
       password: [postgres password]
       database: [postgres database]

3) Install rvm (everything is easier that way) and then `rvm install 1.9.2`.

4) gem install bundler

5) Pull down the code from here, and get into the directory which contains "Gemfile"

6) bundle install

7) rake db:schema:load

