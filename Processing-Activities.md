In order to process activities published to RabbitMQ by your application, you'll need a daemon that is capable of ingesting various message types and handler implementations that do the work.

The [`sample-stream-service`](https://github.com/RealSelf/sample-stream-service) provides a reference implementation that you can use as a starting point for creating your first daemon.

1. Fork the [`sample-stream-service`](https://github.com/RealSelf/sample-stream-service) project.
1. [Implement your handlers](Implementing-Handlers)
1. [Configure your daemon](Daemon-Configuration), and start it up
