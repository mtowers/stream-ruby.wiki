In order to process activities published to RabbitMQ by your application, you'll need a daemon that is capable of ingesting various message types and handler implementations that do the work.

The [`sample-daemon`](https://github.com/RealSelf/sample-daemon) provides a reference implementation that you can use as a starting point for creating your first daemon.

1. Fork the [`sample-daemon`](https://github.com/RealSelf/sample-daemon) project.
1. [Implement your handlers](Implementing-Handlers)
1. [Configure your daemon](Daemon-Configuration), and start it up
