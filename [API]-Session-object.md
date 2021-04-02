Get the details and files of a session.

ⓘ The [Daily Session object](https://github.com/meditohq/medito-app/wiki/%5BAPI%5D-Daily-session-object) has the same structure.

## Endpoint

**GET**  `/items/sessions/{{id}}`

## **Parameters**
**ⓘ Parameters are mandatory**

`?fields=*,author.html,audio.file.id,audio.file.voice,audio.file.length`

## The session object

Session with **`id`** is `47`.

```json
{
  "data": {
    "id": 47,
    "title": "Mantra meditation for sleep",
    "alternative_title": "Giovanni - Mantra meditation for sleep",
    "subtitle": "10 - 15 min",
    "description": "Calm down your mind and refine your awareness by replacing your many thoughts with a single mantra. This is a great way to prepare the mind for sleep. The mantra is practiced in four stages: out loud, whispering, thinking, and pure listening.",
    "background_sound": false,
    "cover": "e1f21907-8e97-4b7b-acc1-826e38e11192",
    "background_image": null,
    "color_primary": "#EBE7E4",
    "color_secondary": "#000000",
    "author": {
      "html": "By <a href=\"https://liveanddare.com/\">Giovanni Dienstmann</a>"
    },
    "audio": [
      {
        "file": {
          "id": "6dc8dd3b-d81f-4b73-a7b7-c4fbc9b73e92",
          "voice": "Giovanni",
          "length": "00:15:02"
        }
      },
      {
        "file": {
          "id": "0d169852-9636-4736-b7e3-015b60c7f638",
          "voice": "Giovanni",
          "length": "00:33:27"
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
Can be `null` or `empty`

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

Can be *null* or empty.

---

**`background_image`** *string* {WIP}

Returns the background image id. The image image can be .PNG or .SVG. 

The URL for the image is: `/assets/{{cover}}?download`

Can be *null* or empty. 

If *null*, *color_primary* takes over.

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

    The file ID.

    The URL for the file is:

    /assets/{{audio.file.id}}?download

- `audio.file.voice` *string*

    The name of the voice artist.

- `audio.file.length` *string*

    The length of the file. Always in the HH:MM:SS format
