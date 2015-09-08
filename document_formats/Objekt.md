Throughout the framework, all entities are represented _by reference_ using a common representation of a type and ID pair.

### [Source Code :arrow_right:](https://github.com/RealSelf/stream-ruby/blob/master/lib/realself/stream/activity/objekt.rb)

### Attributes
Property | Value | Required | Description
--- | --- | --- | ---
type | String | true | The data type of the object
id   | String | true | A unique ID for an instance of the object of the specified type

#### Example
```json
"actor": {
  "type": "user",
  "id": "428119"
}
```
