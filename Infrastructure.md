Where all the services and apis currently exist:

### Heroku 
- Rails application
- Sidekiq workers
- Sendgrid email bronze addon
- Postgres Standard 4 addon :moneybag: 
- Redis Cloud 250mb addon
- Heroku scheduler addon
- SSL endpoint addon

### Other Free Heroku apps
- firehose node app
- librarian node app
- gemparser sinatra app
- github sinatra app
- carthageparser sinatra app
- clojars-json clojure app
- firstprbot twitter bot
- github-dispatch ruby app
- github-firehose node app
- libby the libraries hubot
- justopensourced twitter bot
- mix-deps-json elixir app
- travis-rebuilder sinatra app

### Redis Cloud
- memcached

### Digital Ocean
- Elasticsearch

### Hirefire
- heroku autoscaling

### Bugsnag
- error reporting

### DNSimple
- DNS
- Registrar

### Google Apps
- @libraries.io email

<hr>

Plan for the future:

- Use Cloudflare for dns and ssl
- Move postgres, elasticsearch, redis, memcache, cron and main rails apps to https://www.scaleway.com/
- automate server configuration with chef