The basis for Texture Swapper Media loading involves a flexible querying system allowing for the mixing of Local and Web requests to gather media data. By default, the supported types are `local`, `static_web`.

### File Format

To add media using the query system is quite similar to the Media Packs as you place a `JSON` file within the `texture_swapper_queries` of your plugin or within the config folder for the Modpack, following the given format:

```json
{
    "query_entries": [ // Declare a list of `query_entries` in the root object
        {
            "id": "texture_swapper:static_web", // Then add your queries following the support types below
            "rating" : "safe",
            "urls": [
                "https://archive.org/download/Rick_Astley_Never_Gonna_Give_You_Up/Rick_Astley_Never_Gonna_Give_You_Up.mp4"
            ]
        },
        ...
    ]
}
```

#### Static Web

A set of URL's that are just static links to media hosted on the internet. Depending on how spicy the material is, you can declare a `rating` and `tags` array to indicate what content is provided. To create a such a query you need to declare the object with the `"id"` of `"texture_swapper:static_web"`:

```json
{
  "id": "texture_swapper:static_web",
  "rating" : "safe",
  "urls": [
    "https://archive.org/download/Rick_Astley_Never_Gonna_Give_You_Up/Rick_Astley_Never_Gonna_Give_You_Up.mp4"
  ]
}
```

| Key  | Data Type | Description |
| ---- | --------- | ----------- |
| `urls`   | [Required] - String array | An array of url's that will be used to get Media files from using HTTP client |
| `rating` | [Optional] - String | A value restricted to safe(s), questionable(q), or explicit(e) that is designed to indicate to end users what the content rating of the given media may be to restrict if end users have it disabled |
| `tags    | [Optional] - String array | An array of tags that can used to filter against to prevent content from being seen by end users that have it disabled |

#### Local

Mainly used internally for handling images from plugins, local query is designed to load files, or folder of images locally.

| Key  | Data Type | Description |
| ---- | --------- | ----------- |
| `directory`   | [Optional] - String | A path to a directory on the system to attempt to locate media files from |
| `files` | [Optional] - String array | A array of local files that will be loaded as edia files |
| `rating` | [Required] - String | A value restricted to safe(s), questionable(q), or explicit(e) that is designed to indicate to end users what the content rating of the given media may be to restrict if end users have it disabled |
| `tags    | [Optional] - String array | An array of tags that can used to filter against to prevent content from being seen by end users that have it disabled |
