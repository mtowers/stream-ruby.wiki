A chronologically ordered list of [stream-activities](#stream-activity).  In a given `feed`, the `object` component of each `stream-activity` is typically suppressed because the queries that return a `stream` imply the owner.  See [`Getable`](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/feed/getable.rb#L17).

### [Source Code :arrow_right:](https://github.com/RealSelf/stream-ruby/tree/master/lib/realself/feed)

### Attributes
Property | Value | Required | Description
--- | --- | --- | ---
count      | Integer (1..100) | true  | Number of stream-activities contained the current page of the feed. |
before     | String   | false | [BSON ObjectId](http://docs.mongodb.org/manual/reference/object-id/) of the stream-activity that was requested as the upper boundary |
after      | String   | false | [BSON ObjectId of the stream-activity that was requested as the lower boundary |
stream_items | Array    | true  | A JSON array of stream-activities |

### Example
```json
{
  "count": 1,
  "before": null,
  "after": null,
  "stream_items": [
    {
      "id": "5245bb8ba70389f9615db8ad",
      "activity": {
        "prototype": "user.upload.photo",
        "published": "2013-08-14T03:10:19Z",
        "title": "user(14743) upload photo(1051593) to album(1050549)",
        "actor": {
          "type": "user",
          "id": "14743"
        },
        "verb": "upload",
        "object": {
          "type": "photo",
          "id": "1051593"
        },
        "target": {
          "type": "album",
          "id": "1050549"
        },
        "uuid": "6d70eaa4-0766-4949-971d-98740cb9eca1",
        "version": 2
      },
      "reasons": [
        {
          "type": "album",
          "id": "1050549"
        }
      ]
    }
  ]
}
```
