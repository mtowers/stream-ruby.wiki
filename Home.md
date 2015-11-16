**`stream-ruby`** is a production-tested framework for creating social status feeds and asynchronous event processing.

Based on combination of free and open source technologies, it has proven to be a robust and resilient framework responsible for routing and processing millions of application events daily.

### Getting Started
* TODO [Why We Built It](Why-We-Built-It) - What problems needed solving and what alternatives are out there?
* [Service Topology](Service-Topology) - Logical network architecture diagram
* [Installation](Installation) - Setting up required dependencies (mongodb, rabbitmq)
* [Publishing an Activity](Publishing-an-Activity) - How to create an Activity and publish it to RabbitMQ.
* [Processing Activities](Processing-Activities) - How to create a stream daemon and attach it to RabbitMQ

### Documentation
* [Daemon Configuration](Daemon-Configuration) - Configuration options and startup of stream daemons
* [Document Formats](Document-Formats) - Structure and description of the JSON documents
* TODO [Fanout Daemon](Fanout-Daemon) - Accept new activities, look up followers, publish 'fanned out' stream activities
* [Feeds](Feeds) - Supported feed types and features (Capped, Permanant, TTL, Redactable, Unread Countable)
* TODO [Feed Service](Feed-Service) - A single repository that contains both a Sinatra REST service for retrieving feeds and a [sneakers.io](http://sneakers.io) daemon for inserting new activities in to feed collections.
* [Message Handlers](Implementing-Handlers) - Create handlers to process your custom activity types in your [Feed Service](Feed-Service) daemon.
* TODO [Roadmap, Contributions & Bugs](Roadmap) - What's next and how we plan to get there

### Dependencies & References
* [activitystrea.ms](http://activitystrea.ms/) - The basis and inspiration for the Activity document.
* [AMQP](http://www.amqp.org/) - Advanced Message Queueing Protocol
* [mongodb](https://www.mongodb.org/) - Used as the persistent store for feeds, timelines and event logs.
* [RabbitMQ](https://www.rabbitmq.com/) - Message routing, subscriptions and queueing with AMQP.
* [sample-daemon](https://github.com/RealSelf/sample-daemon) - A reference daemon implementation built on [sneakers.io](http://sneakers.io/) and [stream-ruby](https://github.com/RealSelf/stream-ruby)
* [sneakers.io](http://sneakers.io/) - Sneakers is a high-performance background-job processing framework based on RabbitMQ.
