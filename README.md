# README

This is the backend API for the home calendar React application [home-calendar-react](https://github.com/JavaKoala/home-calendar-react).

For the bundled frontend application, see version 1.

## OSX Development Setup

### Install homebrew

https://brew.sh

### Install Mysql

brew install mysql
Don't forget to secure your installation!

### Install Ruby version 4.0.10

I like rbenv, https://github.com/rbenv/rbenv

### Clone the repository

git clone https://github.com/JavaKoala/home_calendar.git

### Application setup (in the folder with the application)

1. gem install bundler
2. bundle install
3. cp config/database.yml.sample config/database.yml
4. update database.yml to your database configuration
5. bundle exec rake db:create
6. bundle exec rake db:migrate
7. bundle exec rake test
8. bundle exec rails server
9. go to http://localhost:3000 in a web browser to see the application

## Docker Build and Run

1. Build image
`docker buildx build --tag home_calendar https://github.com/JavaKoala/home_calendar.git`
2. Run image
```
docker run -it --rm --name home_calendar -p 3000:3000 \
  -e SECRET_KEY_BASE=<<Your Secret Key Base>> \
  -e DATABASE_URL="mysql2://<<Your User>>:<<Your Password>>@host.docker.internal/home_calendar_production" \
  -e RAILS_SERVE_STATIC_FILES=true \
  home_calendar
```
3. Create database
```
docker exec home_calendar bundle exec rails db:create
docker exec home_calendar bundle exec rails db:migrate
```
4. Go to http://localhost:3000 in a web browser to see the application

## Run Continuous Integration

```
bin/ci
```
