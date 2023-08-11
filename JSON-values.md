```jsonc
{
    "status": "success",
    "id": "room id",

    "setting": {
        "game_mode": 0, // 0 = VS race, 1 = coins, 2 = balloons, 19 = private vs, 20 = private coins, 21 = private balloons
        "engine": 1, // 0 = 50cc, 1 = 100cc, 2 = 150cc, 3 = mirror
        "course": "Wii Luigi Circuit (Nintendo)"
        "course_id": 3491 // WBZ id
    },

    "members": [
        {
            "pid": 600000000,
            "friend_code": "1234-5678-9012",
            "name": "no name",
            "guest_name": "no name", // it store here if guest exists
            "vr": 5000,
            "br": 5000
        }
    ]
}
```