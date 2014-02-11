# Developing Bandiera

1. Fork this repo.
2. Run `bundle install`
3. Create a `config/database.yml` file with your database connection details (use `config/database.yml.sample` as a guide).
4. Run `bundle exec rake db:create db:migrate`.
5. Run `RACK_ENV=test bundle exec rake db:create db:migrate`.
6. Run `shotgun -p 5000`

You'll now see the web interface sitting on [http://localhost:5000](http://localhost:5000),
and the API at [http://localhost:5000/api](http://localhost:5000/api).
