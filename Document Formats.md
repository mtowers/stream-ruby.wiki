The stream-ruby framework relies on five basic JSON document types for the purposes of event definition, fanout, retrieval and summarization.

* [Activity](document_formats/Activity) -A unique application event
* [Digest](document_formats/Digest) - A summaray of a series of related activities
* [Feed](document_formats/Feed) - A chronologically ordered list of activities
* [Followed Activity](document_formats/Followed%20Activity) - A unique application event with annotations describing the interested parties (e.g. 'followers') of each component of the activity.
* [Objekt](document_formats/Objekt) - A data type and ID pair
* [Stream Activity](document_formats/Stream%20Activity) - An instance of an activity belonging to a given entity.
