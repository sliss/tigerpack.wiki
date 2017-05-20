```
user: {
    user_id : ObjectId, // ObjectId("507f1f77bcf86cd799439011")
    email: String, // "example@gmail.com"
    name: String, // "Jeff Bezos"
    initials: String, // "JB"
    year: Number, // 2010
    last_check_in_time: Number, // Unix epoch time (in seconds) 1495004357
    location: { // geoJSON location during last checkin
        type: {type: String},
        coordinates: [Number]
    },
    friend_ids: [ObjectId], // array of user's confirmed friends' user_ids
    outgoing_friend_ids: [ObjectId], // array of user_ids of invited users
    incoming_friend_ids: [ObjectId], // array of user_ids that have invited this user
    super_friend_keys: [ObjectId], // array of users' user_ids who've granted precise location-sharing permission
}
```

```
check_in: {
    user_id,
    name,
    year,
    location: { // geoJSON location during last checkin
        type: {type: String},
        coordinates: [Number]
    },
    zone_id,
    zone_name,
    timestamp
}
```

```
// geofenced area, e.g. 5th reunion tent, charter, etc.
zone: {
    zone_id: ObjectId,
    zone_name: String, // "10th"
    coordinates: {
        type: String, // "Polygon"
        coordinates: [[Number]] // [100.0, 0.0], [101.0, 0.0], [101.0, 1.0], [100.0, 1.0], [100.0, 0.0]
    }
}
```