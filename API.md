# Heavily WIP, proceed with caution.

Here are the current differences in the API compared to vanilla and glitch-soc.

Note that unlike vanilla Mastodon and glitch-soc, Chuckya is purely rolling-release; as such, the version numbers shown in the history are for the internal API versions, which should be accessible through GET `/api/v2/instance` under `api_versions.chuckya`. (v0 indicates that a method, entity, etc. was added before the `api_versions.chuckya` field was made available. [See here.](#Instance))

## Added methods
### Bubble domains
#### GET `/api/v1/instances/bubble_domains`
Domains the instance has added to their bubble timeline.

**Returns:** Array of String  
**OAuth:** Public, or User token if limited to users  
**API version history:**  
v0 - added

**Request headers:**
- `Authorization`: Provide this header with `Bearer <user_token>` to gain authorized access to this API method.

**Response:**
- **200 OK:** The complete list of domains in the bubble timeline
```
["mastodon.social","wetdry.world",...,"tech.lgbt"]
```
- **401 Unauthorized:** Invalid or missing Authorization header, if the admin has chosen to show bubble domains to users.
```
{
  "error": "The access token is invalid"
}
```
- **404 Not Found:** The admin has chosen to show bubble domains to no one. The response body is empty; only the HTTP 404 error code is relevant.
```
```
### Status reactions
#### GET `/api/v1/statuses/:id/reactions`
View the emoji reactions on a given status.

**Returns:** Array of [Reaction](#Reaction)  
**OAuth:** Public for public statuses. User token + `read:statuses` for private statuses.  
**API version history:**  
v2 - added

**Request path parameters:**
- `:id`: **Required.** String. The ID of the Status in the database.

**Request headers:**
- `Authorization`: Provide this header with `Bearer <user_token>` to gain authorized access to this API method.

**Query parameters:**
- `max_id`: **Internal parameter.** Use HTTP `Link` header for pagination.
- `since_id`: **Internal parameter.** Use HTTP `Link` header for pagination.
- `limit`: Integer. Maximum number of results to return. Defaults to 30 reactions. Max 60 reactions.

**Response:**
- **200 OK:** A list of emoji reactions on the status
```
[
  {
    "name": "❤️",
    "account": {
      "id": "711345",
      "username": "Norman_Doors",
      "acct": "Norman_Doors@witches.live",
      // ...
    },
    // ...
  },
  // ...
]
```
Because Reaction IDs are generally not exposed via any API responses, you will have to parse the HTTP `Link` header to load older or newer results. See [Paginating through API responses](https://docs.joinmastodon.org/api/guidelines/#pagination) in the upstream documentation for more information.

- **404 Not Found:** Status does not exist or is private
```
{
  "error": "Record not found"
}
```

#### POST `/api/v1/statuses/:id/react/:emoji`
Add an emoji reaction to a status.

**Returns:** [Status](#Status)  
**OAuth:** User token + `write:favourites`  
**API version history:**  
v0 - added

**Request path parameters:**
- `:id`: **Required.** String. The ID of the Status in the database.
- `:emoji`: **Required.** String. The name of the emoji if it's a custom emoji, otherwise a Unicode emoji character.

**Request headers:**
- `Authorization`: Provide this header with `Bearer <user_token>` to gain authorized access to this API method.

**Response:**
- **200 OK:** Added reaction to status or already added same reaction
```
{
  "id": "99734435964706331",
  "created_at": "2018-03-23T17:38:40.700Z",
  // ...
  "reactions": [
    {
      "name": "emojo",
      "me": true,
      "url": "http://localhost:3000/system/custom_emojis/images/000/000/003/original/4ef8ad9cf89a3e50.png",
      "static_url": "http://localhost:3000/system/custom_emojis/images/000/000/003/static/4ef8ad9cf89a3e50.png",
      "count": 1
    }
  ],
  // ...
}
```
- **401 Unauthorized:** Invalid or missing Authorization header
```
{
  "error": "The access token is invalid"
}
```
- **404 Not Found:** Status does not exist or is private
```
{
  "error": "Record not found"
}
```

#### POST `/api/v1/statuses/:id/unreact/:emoji`
Remove an emoji reaction from a status.

**Returns:** [Status](#Status)  
**OAuth:** User token + `write:favourites`  
**API version history:**  
v0 - added

**Request path parameters:**
- `:id`: **Required.** String. The ID of the Status in the database.
- `:emoji`: **Required.** String. The name of the emoji if it's a custom emoji, otherwise a Unicode emoji character.

**Request headers:**
- `Authorization`: Provide this header with `Bearer <user_token>` to gain authorized access to this API method.

**Response:**
- **200 OK:** Removed reaction from status or did not already add reaction
```
{
  "id": "99734435964706331",
  "created_at": "2018-03-23T17:38:40.700Z",
  // ...
  "reactions": [],
  // ...
}
```
- **401 Unauthorized:** Invalid or missing Authorization header
```
{
  "error": "The access token is invalid"
}
```
- **404 Not Found:** Status does not exist or is private
```
{
  "error": "Record not found"
}
```

## Modified entities
### [Account](https://docs.joinmastodon.org/entities/Reaction/)
#### Added attributes
- `avatar_description`  
**Description:** Alternate text that describes what is in the avatar, to be used for the visually impaired or when media attachments do not load.  
**Type:** (NULLABLE) String, or null if alternate text was not provided for the media attachment  
**API version history:**  
v0 - added

- `header_description`  
**Description:** Alternate text that describes what is in the header, to be used for the visually impaired or when media attachments do not load.  
**Type:** (NULLABLE) String, or null if alternate text was not provided for the media attachment  
**API version history:**  
v0 - added

- `remote_limit_reason` (OPTIONAL)  
**Description:** An extra attribute returned only when the account is on a remote instance that has been limited. If true: The reason for the limit.  
**Type:** String  
**API version history:**  
v0 - added

### [Instance](https://docs.joinmastodon.org/entities/Instance/)
#### Added attributes
- `api_versions[chuckya]`  
**Description:** Chuckya API version number that this server implements. Added with commit [`f0453c6ddf2c0d112e945b01fffffd3c6ae51e19`](https://github.com/TheEssem/mastodon/commit/f0453c6ddf2c0d112e945b01fffffd3c6ae51e19) on December 16, 2024.  
**Type:** Integer  
**API version history:**  
v1 - added

- `configuration[polls][allow_media]`  
**Description:** Whether media can be attached alongside polls on this instance.  
**Type:** Boolean  
**API version history:**  
v0 - added

- `configuration[gif_search]`  
**Description:** Info related to GIF search.  
**Type:** Hash  
**API version history:**  
v3 - added

- `configuration[gif_search][enabled]`  
**Description:** Whether GIF search is available on this instance.  
**Type:** Boolean  
**API version history:**  
v3 - added

- `configuration[gif_search][provider]`  
**Description:** If GIF search is available on this instance, the search provider in use.  
**Type:** (NULLABLE) String, or null if GIF search is unavailable  
**API version history:**  
v5 - added

- `configuration[reactions]`  
**Description:** Limits related to reactions.  
**Type:** Hash  
**API version history:**  
v0 - added

- `configuration[reactions][max_reactions]`  
**Description:** The amount of reactions a single user can react to a single Status with on this instance.  
**Type:** Integer  
**API version history:**  
v0 - added

### [Reaction](https://docs.joinmastodon.org/entities/Reaction/)
#### Added attributes
- `id` (OPTIONAL)
**Description:** If the reaction was returned via GET `/api/v1/statuses/:id/reactions`: The ID of the reaction.  
**Type:** String  
**API version history:**  
v4 - added

- `account` (OPTIONAL)  
**Description:** If the reaction was returned via GET `/api/v1/statuses/:id/reactions`: The account that added the reaction.  
**Type:** [Account](#Account)  
**API version history:**  
v2 - added

#### Modified attributes
- `count` (OPTIONAL)  
**Description:** If the reaction is an Announcement reaction or part of a Status entity: The total number of users who have added this reaction.  
**Type:** Integer  
**API version history:**  
v2 - made an optional property mutually exclusive to `account`

- `me` (OPTIONAL)  
**Description:** If there is a currently authorized user and the reaction is an Announcement reaction or part of a Status entity: Have you added this reaction?  
**Type:** Boolean  
**API version history:**  
v2 - made mutually exclusive to `account`

### [Status](https://docs.joinmastodon.org/entities/Status/)
#### Added attributes
- `reactions_count`  
**Description:** How many reactions this status has received.  
**Type:** Integer  
**API version history:**  
v2 - added

- `reactions`  
**Description:** The emoji reactions this status has received.  
**Type:** Array of [Reaction](#Reaction)  
**API version history:**  
v0 - added