**`stream-ruby`** is a production-tested framework for creating social status feeds and asynchronous event processing.

Based on combination of free and open source technologies, it has proven to be a robust and resilient framework responsible for routing and asynchronously processing over 100 million events daily.

### Getting Started
* TODO [Why We Built It](Why-We-Built-It) - What problems needed solving and what alternatives are out there?
* [Service Topology](Service-Topology) - Logical network architecture diagram
* [Installation](Installation) - Setting up required dependencies (Ruby, mongodb, rabbitmq)
* [Publishing an Activity](Publishing-an-Activity) - How to create an Activity and publish it to RabbitMQ.
* [Processing Activities](Processing-Activities) - How to create a stream daemon and attach it to RabbitMQ

### Documentation
* [Daemon Configuration](Daemon-Configuration) - Configuration options and startup of stream daemons
* [Document Formats](Document-Formats) - Structure and description of the JSON documents
* [Feeds](Feeds) - Supported feed types and features (Capped, Permanent, TTL, Redactable, Unread Countable)

* [Message Handlers](Implementing-Handlers) - Create handlers to process your custom activity types in your [Feed Service](Feed-Service) daemon.
* TODO [Roadmap, Contributions & Bugs](Roadmap) - What's next and how we plan to get there

### Examples
* [Sample Stream Service](https://github.com/RealSelf/sample-stream-service) :arrow_upper_right: - A reference implementation of a stream service including:
  * [Fanout Handler](https://github.com/RealSelf/sample-stream-service/blob/master/lib/fanout_handler.rb) - A sample daemon handler that will accept new activities, look up followers, publish 'fanned out' stream activities
  * [Elastic Search Indexer](https://github.com/RealSelf/sample-stream-service/blob/master/lib/index_handler.rb) - A sample handler that will continuously update Elastic Search indexes based on application events.
  * [Newsfeed Handler](https://github.com/RealSelf/sample-stream-service/blob/master/lib/newsfeed.rb) - A sample handler for creating unique social news feeds for users. 
  * [REST Service](https://github.com/RealSelf/sample-stream-service/blob/master/lib/rest_app.rb) - A sample REST service for managing a social graph of follow relationships, paged retrieval of a user newsfeed, unread item counts for newsfeeds and synchronous fanout of new activities.

### Dependencies & References
* [activitystrea.ms](http://activitystrea.ms/) - The basis and inspiration for the Activity document.
* [AMQP](http://www.amqp.org/) - Advanced Message Queueing Protocol
* [mongodb](https://www.mongodb.org/) - Used as the persistent store for feeds, timelines and event logs.
* [RabbitMQ](https://www.rabbitmq.com/) - Message routing, subscriptions and queueing with AMQP.
* [sneakers.io](http://sneakers.io/) - Sneakers is a high-performance background-job processing framework based on RabbitMQ.