When implementing handlers in your feed service REST interface and daemon you can select a feed type and features appropriate for your needs.  Implementing a feed with the desired features involves inheriting from the base feed type you desire and including in the desired feature modules.

Your feed class should then be used by both your Feed Daemon (for writing activities to storage) and Feed Service (for retrievial).  Due to the fact that the daemon and REST service are separate applications, it is recommended that you place your feed implementations in a shared gem file that is used by both.

## Feed Types
The base classes for the supported feed types include implementations for inserting and retrieving new activities and establishing required mongo indexes over the associated feed collections.

* [Permanent](#permanent)
* [TTL](#ttl)
* [Capped](#capped)

## Feed Mixins
Feeds may optionally support additional features through the use of mixed in modules.
* [Getable](#getable)
* [Redactable](#redactable)
* [UnreadCountable](#unreadcountable) [Deprecated]
* [Stateful](#stateful)

---
### Permanent
Activities are stored indefinitely.  Permanent feeds are the simplest type but care should be taken when using them as the underlying collection will grow unbounded.

```ruby
class MyNewsfeed < RealSelf::Feed::Permanent
  FEED_NAME = :newsfeed.freeze

  include Handler::StreamActivity

  def handle(stream_activity)
    owner = stream_activity.owner

    return unless 'user' == owner.type # only store newsfeeds for users

    insert(owner, stream_activity) # implemented by RealSelf::Feed::Permanent
  end

  register_handler('user.upload.photo')
end
```
The above example incorporates both read and write capabilities and can be used both in a REST service and daemon.  When used in a daemon, this example will bind a RabbitMQ routing key of `user.upload.photo` and handle stream activities with the same prototype delivered to the associated queue.

The first time a stream_activity is handled by the daemon, a new collection will be created in mongodb named `user.newsfeed`.  This name is determined by the `owner.type` passed to `insert()` and the `FEED_NAME` declaration.  i.e. `[owner.type].[FEED_NAME]`.

---
### TTL
Activities are stored for a finite period of time, regardless of quantity.  When an activity is inserted in to the feed, after the TTL interval has elapsed, the activity will be automatically removed from the feed.

Configuring a TTL feed is the same as configuring a Permanent feed with the addition of a `FEED_TTL_SECONDS` constant.  New collections will be created using the same rules as described for Permanent feeds.

Note:  Once the mongo collection containing a TTL feed has been created, the TTL interval may not be changed without first dropping the index named `created` on the collection.  See [TTL Indexes :arrow_right:](http://docs.mongodb.org/manual/core/index-ttl/).

```ruby
class MyNewsfeed < RealSelf::Feed::Ttl
  FEED_NAME = :newsfeed.freeze

  include Handler::StreamActivity

  def handle(stream_activity)
    owner = stream_activity.owner

    return unless 'user' == owner.type # only store newsfeeds for users

    insert(owner, stream_activity) # implemented by RealSelf::Feed::Permanent
  end

  register_handler('user.upload.photo')
end
```

---
### Capped
Activities are stored up to a fixed number of total items in the feed.  When the specified maximum size of the feed is reached and a new item is inserted, the oldest item in the feed is discarded.

Capped feeds also provide customization to override the default behavior of disallowing or allowing duplicate activities to be stored in the feed.  By default the Capped feed behaves identically to Permanent and TTL feeds.  However, if `true` is passed for the optional `allow_duplicates` parameter on the `insert()` method, the same activity may be inserted and recorded multiple times in the feed.

Additionally, the `insert()` method accepts a `duplicate_match_criteria` parameter.  This parameter accepts a mongo query that can be used to override the criteria by which duplicate activities are identified.  This allows the caller to define activities that are _semantically equivalent_ even though they may have been issued with distinct UUIDs.

Consider an activity whose prototype is `user.recommend.video`.  This activity type may be encountered multiple times with distinct UUIDs if multiple users recommend the same video.  In this case, you may only want the video recommendation to appear in the feed once, even though it's been recommended multiple times.

```ruby
class Recommendations < RealSelf::Feed::Capped
  FEED_NAME = :recommendations.freeze

  include Handler::StreamActivity

  def handle(stream_activity)
    owner = stream_activity.owner

    return unless 'user' == owner.type # only store for users

    # disallow multiple recommendations for the same video
    duplicate_match_criteria = {:'activity.object' => activity.object.to_h}

    insert(owner, stream_activity, false, duplicate_match_criteria)
  end

  register_handler('user.recommend.video')
end
```

---
### Getable
The `Getable` module provides a single method for paged retrieval of a feed, typically used from a REST service.  This module is included by default in `Permanent` and `Ttl` feeds.  `Capped` feeds may not include this module but do provide an identical API for paged retrieval.

See [getable.rb :arrow_right:](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/getable.rb) for details on using the `get()` method.

---
### Redactable
The `Redactable` module provides two public methods.  The first, `redact()` will mark all instances of a given activity as redacted in a given feed.  Redacted activities are not deleted from the underlying collection but will not be included in results returned from `get()`.

The second method `ensure_index()` will create a MongoDB index on the underlying feed collection over the `redacted` flag in activity documents.  `ensure_index()` is idempotent and may be safely called more than once.  Unless otherwise requested, the index will be created in the background and will only be created once on the first invocation of this method.

`Capped` feeds may not include this module but do provide an identical API for redaction.

See [redactable.rb :arrow_right:](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/redactable.rb)

```ruby
class MyNewsfeed < RealSelf::Feed::Permanent
  FEED_NAME = :newsfeed.freeze

  include Handler::StreamActivity
  include RealSelf::Feed::Redactable

  def handle(stream_activity)
    owner = stream_activity.owner

    return unless 'user' == owner.type # only store newsfeeds for users

    case stream_activity.prototype

    when 'user.redact.activity'
      redact(stream_activity.owner.type, stream_activity.activity.object.id)

    else
      insert(owner, stream_activity) # implemented by RealSelf::Feed::Permanent

    end
  end

  register_handler('user.redact.activity')
  register_handler('user.upload.photo')
end
```

---
### UnreadCountable [DEPRECATED]
Note: This mixin module will be removed on next major release, use `Stateful` module instead.

The `UnreadCountable` module provides methods for managing a count of unread items in a newsfeed.  It accomplishes this by creating a new collection in MongoDB whose name is the same as that used for the feed, suffixed with `unread_count`.  e.g. `user.newsfeed.unread_count`.

`UnreadCountable` also exposes an `ensure_index()` method that will create a MongoDB index on the `unread_count` collection.  `ensure_index()` is idempotent and may be safely called more than once.  Unless otherwise requested, the index will be created in the background and will only be created once on the first invocation of this method.

`UnreadCountable` may be mixed in to any feed type.

See [unread_countable.rb](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/unread_countable.rb)

```ruby
class MyNewsfeed < RealSelf::Feed::Permanent
  FEED_NAME = :newsfeed.freeze

  include Handler::StreamActivity
  include RealSelf::Feed::UnreadCountable

  def handle(stream_activity)
    owner = stream_activity.owner

    return unless 'user' == owner.type # only store newsfeeds for users

    result = insert(owner, stream_activity)
    increment_unread_count(owner) if 1 == result.n # only increment if a document was successfully added
  end

  register_handler('user.upload.photo')
end
```

---
### Stateful
The `Stateful` module provides methods for managing a number of [states](https://github.com/RealSelf/stream-ruby/wiki/States) (includes unread_count among other states) in a newsfeed.  It accomplishes this by creating a new collection in MongoDB whose name is the same as that used for the feed, suffixed with `state`.  e.g. `user.newsfeed.state`.

`Stateful` also exposes an `ensure_index()` method that will create a MongoDB index on the `state` collection.  `ensure_index()` is idempotent and may be safely called more than once.  Unless otherwise requested, the index will be created in the background and will only be created once on the first invocation of this method.

`Stateful` may be mixed in to any feed type.
It replaces `UnreadCountable` mixin.

States that `RealSelf::Feed::Stateful` provide includes:
* `State::UnreadCountable`
* `State::Bookmarkable`
* `State::Sessioned`

See [stateful.rb](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/stateful.rb)
* See [unread_countable.rb](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/state/unread_countable.rb)
* See [bookmarkable.rb](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/state/bookmarkable.rb)
* See [sessioned.rb](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/state/sessioned.rb)

```ruby
class MyNewsfeed < RealSelf::Feed::Permanent
  FEED_NAME = :newsfeed.freeze
  BOOKMARK_KEY = :sessioned_bookmark.freeze

  include Handler::StreamActivity
  include RealSelf::Feed::Stateful

  def handle(stream_activity)
    owner = stream_activity.owner

    return unless 'user' == owner.type # only store newsfeeds for users
    remove_bookmark(owner, BOOKMARK_KEY) unless is_session_alive?(owner) # Remove previously remembered position if session is dead

    touch_session(owner) # start/extend this user's session.

    result = insert(owner, stream_activity)
    increment_unread_count(owner) if 1 == result.n # only increment if a document was successfully added
  end

  register_handler('user.upload.photo')
end
```