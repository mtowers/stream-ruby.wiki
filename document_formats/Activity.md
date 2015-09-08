A JSON document representing a specific application event.

### [Source Code :arrow_right:](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/stream/activity/activity.rb)

## Attributes
Property | Value | Required | Description
--- | --- | --- | ---
prototype | String | true | A string representing the RabbitMQ routing key associated with the activity type.  Typically of the form ``[actor.type].[verb].[object.type]``
published | String date-time | true | [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Combined_date_and_time_representations) compliant string representing the time that the activity occurred.
title | String | true | A sentence describing the activity.
actor | [Objekt](Objekt) | true | The person or entity that initiated the Activity.
verb | String | true | The action taken by the actor.
object | [Objekt](Objekt) | true | The entity on which the action was taken.
target | [Objekt](Objekt) | false | The indirect object of the action that was taken.
extensions | Hash | false | A hash containing other named [Objekt](Objekt)s that are related to this activity.
uuid | UUID | true | A [Universally unique identifier](https://en.wikipedia.org/wiki/Universally_unique_identifier) for the Activity.
version | Integer | true | The version of the activity document format.

## Example
```json
{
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
}
```
