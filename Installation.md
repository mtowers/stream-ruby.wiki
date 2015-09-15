The primary components required to set up a feed system are:

* MongoDB (~= 2.4)
* RabbitMQ (>= 3.1.5)
* Ruby (>= 2.2)

## MongoDB
The current implementation has been tested in a production environment with MongoDB 2.4.  Note: MongoDB 3.x and the associated Ruby drivers introduce breaking changes that are not compatible with the current `stream-ruby` gem.

[Download MongoDB 2.4.14](https://www.mongodb.org/downloads#previous)

## RabbitMQ
The current implementation has been tested in a production environment with RabbitMQ 3.1.5.  There are no known breaking issues with later versions.

[Download RabbitMQ](http://www.rabbitmq.com/download.html)

## Ruby
The current implementation has been tested in a production environment Ruby 2.2.2.  In our environments we manage Ruby runtime environments with RVM.

[Install RVM](https://rvm.io/)

OR

```bash
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
```

```bash
$ curl -sSL https://get.rvm.io | bash -s stable --ruby=2.2.2
```

### Ruby Gems

Due to some breaking changes in the MongoDB Ruby drivers, the current release of `stream-ruby` requires the following:

* bson_ext (1.9.2)
* mongo (1.9.2)
