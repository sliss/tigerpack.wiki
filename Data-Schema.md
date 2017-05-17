```
user: {
    user_id : ObjectId, // ObjectId("507f1f77bcf86cd799439011")
    email: String, // "example@gmail.com"
    name: String, // "Jeff Bezos"
    class_year: Number, // 2010
    last_checkin: Number, // Unix epoch time (in seconds)
    location: { // geoJSON location during last checkin
        type: {type: String},
        coordinates: [Number]
    },
    friend_keys: [ObjectId], // array of user's confirmed friends' user_ids
    outgoing_friend_keys: [ObjectId], // array of user_ids of invited users
    incoming_friend_keys: [ObjectId], // array of user_ids that have invited this user
    group_keys: [ObjectId], // array of user's confirmed group_ids
    incoming_group_keys: [ObjectId] // array of groups that have invited this user
}
```

```
group: {
    group_id: ObjectId, // ObjectId("507f1f77bcf86cd799439011")
    name: String, // "Ski Team"
    member_keys: [ObjectId], // array of user_ids of this group's members
    message_keys: [ObjectId] // array of message_ids of this group's messages
}
```

```
zone: {
    zone_id: ObjectId,
    zone_name: String, // "10th"
    coordinates: {
        type: String, // "Polygon"
        coordinates: [[Number]] // [100.0, 0.0], [101.0, 0.0], [101.0, 1.0], [100.0, 1.0], [100.0, 0.0]
    }
}
```