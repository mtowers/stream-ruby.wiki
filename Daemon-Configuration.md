All of the configuration and startup code for the sample-daemon can be found in [bin/sample-daemon](https://github.com/RealSelf/sample-daemon/blob/master/bin/sample-daemon).  This example contains the configuration of the Sneakers daemon, handler initialization parameters, worker configuration, and monitoring (optional).

### Sneakers Configuration
The sample-daemon uses standard [Sneakers configuration options](https://github.com/jondot/sneakers/wiki/Configuration).
```ruby
Sneakers.configure({
  :ack              => true,
  :amqp             => ENV.fetch('RABBITMQ_URL', 'amqp://guest:guest@localhost:5672'),
  :daemonize        => false, # use with caution
  :durable          => true,
  :env              => ENV.fetch('DAEMON_ENV','development'),
  :exchange_type    => 'topic',
  :handler          => Sneakers::Handlers::Maxretry, # (optional) enables retries on error
  :heartbeat        => 100,
  :log              => ENV.fetch('DAEMON_LOG', STDOUT),
  :metrics          => (Sneakers::Metrics::NewrelicMetrics.new if ENV['NEW_RELIC_LICENSE_KEY']),
  :prefetch         => 1,
  :retry_max_times  => 3,
  :retry_timeout    => 10000, # msec
  :threads          => 1, # don't use > 1 - use more workers instead
  :workers          => 1
})
```

_Note: It is not recommended to use the built in `daemonize` functionality in Sneakers. See: [https://github.com/jondot/sneakers/issues/86]()_


### Handler Initialization Parameters
If you want to pass a standard set of initialization parameters to your handlers such as a database client connection or environment parameters, you can define them here.  Any handler parameters defined here will be passed as Ruby 2.0 named parameters to the `initialize` method in your handlers.
```ruby
handler_params = {
  :debug_mode => true
}
```

### Worker Configuration
The worker configuration is where you define the RabbitMQ exchange and queue names to which your daemon will connect.  The configuration options available here are a superset of those available to standard [Sneakers Workers](https://github.com/jondot/sneakers/wiki/Configuration#workers).  `stream-ruby` provides [standard worker implementations](https://github.com/RealSelf/stream-ruby/tree/master/lib/realself/daemon) for the `Activity`, `StreamActivity` and `Digest` [document formats](Document-Formats).

The example below configures a worker capable of distributing StreamActivity messages to registered handlers.
```ruby
worker_config = {
  :enable_retry     => true,
  :enclosure        => TestEnclosure,
  :exchange_name    => ENV.fetch('STREAM_ACTIVITY_EXCHANGE', 'your-project.stream_activity'),
  :handler_params   => handler_params, # passed as named parameters
  :queue_name       => ENV.fetch('STREAM_ACTIVITY_QUEUE', 'your-project.stream_activity')
}

RealSelf::Daemon::StreamActivityWorker.configure(worker_config)
```
Parameter | type | Description
---|---|---
`enable_retry` | bool | Route `:reject`ed messages to a dead letter exchange of the name `dlx.[YOUR QUEUE NAME]`
`enclosure` | Module | (optional) Provides a common location for the implementation of exception handling across all handler instances. See [Enclosures](Implementing-Handlers#enclosures).
`exchange_name` | String | The RabbitMQ exchange name
`handler_params` | Hash | Initialization for handler instances, passed as named parameters to handler constructors
`queue_name` | String | The RabbitMQ queue name

### Monitoring & Metrics
See [Sneakers Metrics](https://github.com/jondot/sneakers/wiki/Metrics).
```ruby
Sneakers::Metrics::NewrelicMetrics.eagent ::NewRelic
RealSelf::Daemon::StreamActivityWorker.include ::NewRelic::Agent::Instrumentation::ControllerInstrumentation
RealSelf::Daemon::StreamActivityWorker.add_transaction_tracer :work_with_params, name: 'MetricsWorker', params: 'args[0]'
```

### Starting Sneakers
The example uses Ruby's [`ObjectSpace`](http://ruby-doc.org/core-2.2.3/ObjectSpace.html) to locate all `Sneakers::Worker` implementations required in the runtime environment, and then passes them to the Sneakers startup code.
```ruby
WORKERS = []
ObjectSpace.each_object Class do |c|
  WORKERS << c if c.ancestors.include?(Sneakers::Worker) && c.configured
end

Sneakers::Runner.new(WORKERS).run
```