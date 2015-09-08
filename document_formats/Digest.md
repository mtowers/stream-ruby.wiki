An extensible document structure designed to represent a summary of activities of interest to a given user or entity, covering a specified time interval.  This document type was developed initially to facilitate periodic email notifications containing a representative summary of past activity around content that a given user follows.

The implementation here makes no assumptions about the type of content being summarized.  Consumers of the digest document are responsible for implementing a [Summarizable](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/stream/digest/summarizable.rb) class that contains the logic for summarizing a series of related activities.

### Attributes
Property | Value | Required | Description
--- | --- | --- | ---
[interval](#interval) | Integer | true | The time interval in seconds over which the digest document summarizes activities
[owner](#owner) | [Objekt](Object.md) | true | The entity for which the digest was produced
[stats](#stats) | Hash | true | A hash representing the number of objects of each data type that are being summarized in the digest.
[summaries](#summaries) | Hash | true | A hash with keys representing the data types being summarized, and values representing instances of each data type being summarized.
[type](#type) | String | true | A descriptor for the type of digest (e.g. subscriptions, notifications, messages)
[version](#version) | Integer | true | The version of the digest document format
---

#### `interval`
An integer representing the time span in seconds covered by the digest.

##### Example:

```json
"interval": 86400
```

#### `owner`
A hash containing a [Objekt](Objekt.md) representing the owner (recipient) of the digest.

##### Example:
```json
"owner": {
  "type": "user",
  "id": "428119"
}
```
---

#### `stats`
A hash representing the number of objects of each data type that are being summarized in the digest.  For example, a key-value pair of `"dr" : 4`, would indicate that of the doctors that the owner (recipient) of the digest follows, 4 of them had activity included in the current digest.  

_Note:  Data types with no activity in the current digest period will be omitted from the `stats` hash._

##### Example:
```json
"stats": {
  "dr": 4,
  "question": 1,
  "review": 3
}
```
---

#### `summaries`

A hash with keys representing the data types being summarized, and values representing instances of each data type being summarized.  The value stored under each content type key is also a hash, where each key is the ID of a content item, and the associated value is the detail of the activity around that item.

Note that the the value associated with the content id is a *two element array.*  The first item in the array is an [Objekt](Objekt.md) representing the content item being summarized.  The ID for this [Objekt](Objekt.md) _MUST_ be the same as the parent hash key.

The second item in the array contains the summary of activity recorded for the content item as provided by an implementation of [Summarizable](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/stream/digest/summarizable.rb).  

In this example, we are assuming an implementation for the data type `Question` representing two types of activity around the question.  `"public_note": true` indicates that a community manager added a public note to the question.  The `“answer”: {...}` clause indicates that there were 4 new answers added to the question, and that the content ID of the most recent answer was `1121463`.

_Note:  Data types with no activity in the current digest period will be omitted from the `objects` hash._

##### Example
```json
"summaries": {
  "question": {
    "55198": [
      {
        "type": "question",
        "id": "55198"
      },
      {
        "public_note": true,
        "answer": {
          "count": 4,
          "last": {
            "type": "answer",
            "id": "1121463"
          }
        }
      }
    ]
  }
}
```
---

### `type`
The type of digest that the document represents.  While not enforced by the digest document, some digest types that we found useful are as follows:

* `notifications` - The digest contains activity around content that the owner *created*.  e.g. A user commented _your_ photo, added a photo *your* album, etc.
* `subscriptions` - The digest contains activity around content that the owner *follows* but did not create.  e.g. Someone added a photo to an album you follow, added an entry to their wall, etc.
* `messages` - The digest contains a summary of private messages the owner has received from other users.

#### Example:

```json
"type" : “notifications”
```
---

#### `version`
A version number representing the format of the digest document.  The only legal value is `1`.

##### Example:

```json
"version": 1
```
