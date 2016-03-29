Where all the services and apis currently exist:

### Heroku 
- Rails application (eu)
- Sidekiq workers (eu)
- Sendgrid email bronze addon (us)

- Heroku scheduler addon (eu)

### Scaleway
- Postgres (eu)

### Redis Cloud
- redis 250mb (eu)
- memcached (eu)

### Digital Ocean
- Elasticsearch (us)

### Hirefire
- heroku autoscaling

### Bugsnag
- error reporting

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

- Move elasticsearch, redis, memcache, cron and main rails apps to https://www.scaleway.com/
- automate server configuration with chef