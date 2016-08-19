### States
When including `Stateful` module in your feed class, it will provide methods for managing number of states.

---
### Source
See [stateful.rb](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/stateful.rb)
* See [unread_countable.rb](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/state/unread_countable.rb)
* See [bookmarkable.rb](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/state/bookmarkable.rb)
* See [sessioned.rb](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/state/sessioned.rb)

---
### Example
A Feed that maintains user's last read position by placing a bookmark, and this bookmark will get auto reset if that user goes inactive for more than 60 minutes.
```ruby
class MyNewsfeed < RealSelf::Feed::Permanent
  FEED_NAME = :newsfeed.freeze
  BOOKMARK_KEY = :sessioned_bookmark.freeze
  SESSION_EXPIRE_AFTER_SECONDS = 60 * 60 # 60 minutes. If not defined, default to 30 minutes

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

  # Override RealSelf::Feed::Getable#get
  def get(owner, count = nil, before = nil, after = nil, query = {}, include_owner = true, sort = Mongo::Index::DESCENDING)

    # page using remembered position if session is alive, and before/after param is not specified.
    if before.nil? && after.nil? && is_session_alive?(owner)
      after = get_bookmark(owner, BOOKMARK_KEY).to_s
    end

    touch_session(owner) # Custom logic to extend/start user's session when users request for their feed
    feeds = super(owner, count, before, after, query, include_owner, sort) # Calls Getable#get.
    
    set_bookmark(owner, feeds[:stream_items][0][:id], BOOKMARK_KEY) # Place the bookmark at the first returned feed item
    feeds
  end

  register_handler('user.upload.photo')
  register_handler('user.create.review')
  register_handler('user.reply.comment')
end
```