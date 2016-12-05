The first step in adding a new activity to a feed is to publish it to RabbitMQ for ingestion by your fanout daemon.

The `stream-ruby` library includes a basic RabbitMQ [Publisher](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/stream/publisher.rb) class.  When you create an instance of the publisher class, it will connect to RabbitMQ, and create a `durable` `topic` exchange of the specified if it does not already exist.

When the activity is published, the message routing key will be the same as the `prototype` attribute of the supplied activity with the `persistent` attribute set to `true`.

### Example
```ruby
require 'realself/stream'

rmq_config = {
  :host       => 'localhost',
  :port       => 5672,
  :heartbeat  => 60,
  :vhost      => '/'
  :user       => 'guest',
  :pass       => 'guest',
}

# Suggested naming convention for exchanges and queues
# http://thoai-nguyen.blogspot.com/2012/05/rabbitmq-exchange-queue-name-convention.html
exchange  = 'stream.e.topic.DEVELOPMENT.activity'

publisher = RealSelf::Stream::Publisher.new(RMQ_CONFIG, exchange)

actor     = RealSelf::Stream::Objekt.new('user', 1234)
verb      = 'upload'
object    = RealSelf::Stream::Objekt.new('photo', 4567)

activity  = RealSelf::Stream::Activity.new(
              "#{actor.type}(#{actor.id}) #{verb} #{object.type}(#{object.id})",
              DateTime.now,
              actor,
              verb,
              object)

publisher.publish(activity, activity.prototype, RealSelf::ContentType::ACTIVITY)
```

⚠️  Event publishing with the `bunny` gem and by extension `stream-ruby`, is NOT thread-safe.  While some attempts have been made in the implementation of the Publisher class to ameliorate this problem, the code should not be considered safe to run in a multi-threaded environment.  The preferred scaling strategy for publishing is to spawn multiple isolated processes.