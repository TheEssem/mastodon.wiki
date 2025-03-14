# Heavily WIP, proceed with caution.

Here are the current differences in the API compared to vanilla and glitch-soc.

Note that unlike vanilla Mastodon and glitch-soc, Chuckya is purely rolling-release; as such, the version numbers shown in the history are for the internal API versions, which should be accessible through GET `/api/v2/instance` under `api_versions.chuckya`.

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

**Returns:** Array of StatusReaction  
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