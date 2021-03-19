Get the details and files of a session.

## Endpoint

**GET**  `/items/sessions/:id`

## **Parameters**

?fields=*,author.html,audio.file.id,audio.file.voice,audio.file.length

## The session object

Session with **`id`** is `11`.

```json
{
  "data": {
    "id": 47,
    "title": "Mantra meditation for sleep",
    "alternative_title": "Giovanni - Mantra meditation for sleep",
    "description": "Calm down your mind and refine your awareness by replacing your many thoughts with a single mantra. This is a great way to prepare the mind for sleep. The mantra is practiced in four stages: out loud, whispering, thinking, and pure listening.",
    "background_sound": false,
    "cover": "e1f21907-8e97-4b7b-acc1-826e38e11192",
    "color_primary": "#EBE7E4",
    "color_secondary": "#000000",
    "author": {
      "name": "Giovanni Dienstmann",
      "html": "By <a href=\"https://liveanddare.com/\">Giovanni Dienstmann</a>"
    },
    "audio": [
      {
        "file": {
          "id": "da3562eb-e83b-4589-bfb3-619349b18885",
          "voice": "Giovanni"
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

Returns the id of the PNG or SVG image. To retrieve the image you can format the URL this way:

DOMAIN/assets/cover id

---

**`color_primary`** *string*

Always starts with `#`. Used as a main color on the session's settings and player screen.

---

**`color_secondary`** *string*

Always starts with `#`. Used as a secondary color on the session's settings and player screen.

---

**`author.html`** *associative array*

A key-value pair that you use on the session' settings and player screen. It always contains HTML tags.
Can be `null` or `empty`

---

**`audio`** *array containing objects*

A list of audio files for this session, meant to be displayable to the user on the session's settings screen.