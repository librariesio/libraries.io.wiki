Where all the services and apis currently exist:

### Heroku 
- Rails application
- Sidekiq workers
- Sendgrid email bronze addon
- Heroku scheduler addon

### Scaleway
- Postgres
- Elasticsearch
- Redis

### Redis Cloud
- memcached

### Hirefire
- heroku autoscaling

### Bugsnag
- error reporting

### Monitoring
- datadog

### Cloudflare
- DNS
- SSL

### DNSimple
- Registrar

### Google Apps
- @libraries.io email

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

<hr>

Plan for the future:

- Move memcache, cron and main rails apps to https://www.scaleway.com/
- automate server configuration with chef