# Session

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
    "id": 11,
    "title": "Science of meditation",
    "alternative_title": null,
    "subtitle": "5 - 10 min",
    "description": "In this session, we'll [consider](test) the science behind meditation. Meditation has been shown to increase brain matter in the hippocampus, improve memory, increase density in the pre-frontal cortex, improve problem solving and regulation of emotions, and shrink the amygdala, reducing anxiety and stress.",
    "background_sound": true,
    "cover": "623f9231-5043-4bde-8bf8-660bdcfcf273",
    "color_primary": "#C2FFEC",
    "color_secondary": "#000000",
    "author": {
      "html": "By <a href=\\"<https://www.uclahealth.org/marc/mindful-meditations\\">UCLA</a>">
    },
    "audio": [
      {
        "file": {
          "id": "1e78e040-4ffb-4d42-a32c-97060126defb",
          "voice": "Will",
          "length": "00:05:02"
        }
      },
      {
        "file": {
          "id": "328a76d8-81e5-4dc3-9d7e-04e1d826492a",
          "voice": "Will",
          "length": "00:10:03"
        }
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