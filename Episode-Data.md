## Request

#### Request Endpoint
`/api/{type}/{id}`

###### Request Endpoint Parameters

| Parameter | Notes |
|---|---|
| `{type}` | Episode `type` <br /><br /> Accepted values: `episode`, `snack` |
| `{id}` | Episode `id` |

#### Request Method
`GET`

## Response

#### Response Type
JSON

#### Response Example

	{
	  "title": "#9: Exclusive interview with Gabe Newell",
	  "release": "12/08/2009",
	  "url": "http://127.0.0.1:8000/episode/9",
	  "file": "https://s3.amazonaws.com/steamchatepisodes/episode/steamcast_episode9.mp3",
	  "duration": 5303,
	  "mask": null,
	  "colour": null,
	  "background": null
	}