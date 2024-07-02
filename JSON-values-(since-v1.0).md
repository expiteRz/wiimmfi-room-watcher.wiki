```json
{
  "status": "success",
  "id": "VI24",
  "setting": {
    "game_mode": 0, // 0 = VS race, 1 = coins, 2 = balloons, 19 = private vs, 20 = private coins, 21 = private balloons
    "game_mode_text": "Public VS",
    "race_count": 21,
    "engine": 2, // 0 = 50cc, 1 = 100cc, 2 = 150cc, 3 = mirror
    "engine_text": "150cc",
    "course_id": 3452, // WBZ id
    "course": "Wii Moonview Highway (Nintendo)",
    "thumbnail_url": "https://mario.wiki.gallery/images/thumb/d/db/Moonviewhighway.png/800px-Moonviewhighway.png"
  },
  "player_amount": 1,
  "members": [
    {
      "pid": 600000000,
      "friend_code": "1234-5678-9012",
      "name": "no name",
      "guest_name": "guest name", // if guest visits
      "vr": 9000,
      "br": 4000,
      "role": "guest", // "host", "guest", "viewer", "connect"
      "finish_times": [ // milliseconds, 2 values if guest visits
        123456,
        234567
      ],
      "course": {
        "id": 3452,
        "name": "Wii Moonview Highway (Nintendo)",
        "category": "Nintendo"
      },
      "combos": [ // 2 objects if guest visits
        {
          "character": {
            "id": 22,
            "name": "Funky Kong"
          },
          "vehicle": {
            "id": 23,
            "name": "Flame Runner"
          }
        },
        {
          "character": {
            "id": 22,
            "name": "Funky Kong"
          },
          "vehicle": {
            "id": 23,
            "name": "Flame Runner"
          }
        }
      ],
      "delay_time": 28, // milliseconds
      "conn_fail": 0
    }
  ]
}
```