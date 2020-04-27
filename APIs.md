# **This is an Overview of the APIs used in this project:**

## [OpenDotaAPI](https://docs.opendota.com/)

### GET /players/{account_id}
Output:

`{</p>
  "tracked_until": "string",</p>
  "solo_competitive_rank": "string",</p>
  "competitive_rank": "string",</p>
  "rank_tier": 0,
  "leaderboard_rank": 0,
  "mmr_estimate": {
    "estimate": 0,
    "stdDev": 0,
    "n": 0
  },
  "profile": {
    "account_id": 0,
    "personaname": "string",
    "name": "string",
    "plus": true,
    "cheese": 0,
    "steamid": "string",
    "avatar": "string",
    "avatarmedium": "string",
    "avatarfull": "string",
    "profileurl": "string",
    "last_login": "string",
    "loccountrycode": "string",
    "is_contributor": false
  }
}`

### GET /players/{account_id}/peers
Output:

`[
  {
    "account_id": 0,
    "last_played": 0,
    "win": 0,
    "games": 0,
    "with_win": 0,
    "with_games": 0,
    "against_win": 0,
    "against_games": 0,
    "with_gpm_sum": 0,
    "with_xpm_sum": 0,
    "personaname": "string",
    "name": "string",
    "is_contributor": true,
    "last_login": "string",
    "avatar": "string",
    "avatarfull": "string"
  }
]`

### GET /players/{account_id}/pros
Output:

`[
  {
    "account_id": 0,
    "name": "string",
    "country_code": "string",
    "fantasy_role": 0,
    "team_id": 0,
    "team_name": "string",
    "team_tag": "string",
    "is_locked": true,
    "is_pro": true,
    "locked_until": 0,
    "steamid": "string",
    "avatar": "string",
    "avatarmedium": "string",
    "avatarfull": "string",
    "profileurl": "string",
    "last_login": null,
    "full_history_time": null,
    "cheese": 0,
    "fh_unavailable": true,
    "loccountrycode": "string",
    "last_played": 0,
    "win": 0,
    "games": 0,
    "with_win": 0,
    "with_games": 0,
    "against_win": 0,
    "against_games": 0,
    "with_gpm_sum": 0,
    "with_xpm_sum": 0
  }
]`