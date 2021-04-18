Get the details and files of a daily meditation session.

ⓘ The [Session object](https://github.com/meditohq/medito-app/wiki/%5BAPI%5D-Session-object) has the same structure.

## Endpoint

**GET**  `/items/dailies/{{id}}`

## **Parameters**
**ⓘ Parameters are mandatory**

`?fields=*,author.body,audio.file.id,audio.file.voice,audio.file.length`

## The session object

Daily with **`id`** is `2`.

```json
{
  "data": {
    "id": 2,
    "title": "Daily meditation",
    "alternative_title": "Daily meditation 2",
    "subtitle": "A new session each day",
    "description": "A different meditation session each day to help you develop a greater sense of awareness in the present moment.",
    "background_sound": true,
    "cover": "1a53a6d5-7558-49d8-8c3f-ad0cc5d8f3ca",
    "color_primary": "#FFD6C2",
    "color_secondary": "#000000",
    "author": null,
    "audio": [
      {
        "file": {
          "id": "22615404-a2af-4aa3-91b6-4b81e6285098",
          "voice": "Will",
          "length": "00:05:02"
        }
      },
      {
        "file": {
          "id": "200f96b1-4d59-4383-a205-b6a98c77ed01",
          "voice": "Will",
          "length": "01:08:45"
        }
      }
    ]
  }
}
```

## Attributes

**`id`** *number*

Unique identifier for the object.

---

**`title`** *string*

The session’s title, meant to be displayable to users. It is displayed when choosing the session's settings, when listening to the session or whenever it is shown in a folder.

---

**`alternative_title`** *string*

DBD

---

**`subtitle`** *string*

The session’s subtitle, meant to be displayable to users. It is displayed whenever it is shown in a folder. 
Can be `null` or`empty`

---

**`description`** *string*

The session's description, meant to be displayable to users on the session's settings screen. It contains any sort of HTML tags.

---

**`background_sound`** *boolean*

Returns `true` if the session should have the background sounds option. 
Returns `false` or `null` if not.

---

**`cover`** *string*

Returns the cover image id. The cover image can be .PNG or .SVG. 

The URL for the image is:
 
`/assets/{{cover}}?download`

---

**`color_primary`** *string*

Always starts with `#`. Used as a main color on the session's settings and player screen.

---

**`color_secondary`** *string*

Always starts with `#`. Used as a secondary color on the session's settings and player screen.

---

**`author.html`** *associative array*

A key-value pair that you use on the session' settings and player screen. It contains HTML tags.
Can be `null` or `empty`

---

**`audio`** *array containing objects*

A list of audio files for this session, meant to be displayable to the user on the session's settings screen.

Child attributes:

- `audio.file.id` *number*

    The file ID

    The URL for the file is:

    /assets/{{audio.file.id}}?download

- `audio.file.voice` *string*

    The name of the voice artist.

- `audio.file.length` *string*

    The length of the file. Always in the HH:MM:SS format