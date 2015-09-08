A "fanned-out" representation of an activity, annotated with the ID entity being notified of the original event, and a list of the components in the original activity that the owner was following at the time the Stream Activity was generated.

##### [Source Code :arrow_right:](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/stream/activity/stream_activity.rb)

##### Attributes
Property | Value | Required | Description
--- | --- | --- | ---
object | [Object](https://github.com/RealSelf/sockeye/wiki/Formats#object) | false | The owner of the stream activity.
activity     | [Activity](https://github.com/RealSelf/sockeye/wiki/Formats#activity) | true | The original activity that was fanned out
reasons    | Array[[Objekt](https://github.com/RealSelf/sockeye/wiki/Formats#object)] | true | Objects contained in the Activity that the user was following at the time the StreamActivity was created


##### Example
In the following example, `dr:26490` answered `question:1091821` and `user:1234` was following `dr:26490` at the time the question was answered.

```json
{
    "object": {
      "type": "user",
      "id" : "1234"
    },
    "activity": {
        "title": "dr(26490) author answer(1093773) about question(1091821)",
        "published": "2013-09-27T17:08:26+00:00",
        "actor": {
            "type": "dr",
            "id": "26490"
        },
        "verb": "author",
        "object": {
            "type": "answer",
            "id": "1093773"
        },
        "extensions": {
            "topic" : {
                "type": "topic",
                "id": "265299"
            }
        },
        "uuid": "6d70eaa4-0766-4949-971d-98740cb9eca1",
        "target": {
            "type": "question",
            "id": "1091821"
        }
    },
    "reasons": [
        {
            "type": "dr",
            "id": "26490"
        }
    ]
}
```
