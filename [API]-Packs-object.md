Get a list of all packs.

## Endpoint

**GET**  `/items/packs`

## **Parameters**
N/A


## The packs object

```json
{
  "data": [
    {
      "title": "Walking Meditation",
      "subtitle": "Meditation for body & mind",
      "type": "folder",
      "id": "26",
      "color_primary": "#C2FFCA",
      "color_secondary": "#000000",
      "cover": "1c4ad638-0009-4d14-b298-75f724954885",
      "background_image" : null
    },
    {
      "title": "Gratitude",
      "subtitle": "Find appreciation in daily life",
      "type": "folder",
      "id": "10",
      "color_primary": "#FADEA0",
      "color_secondary": "#000000",
      "cover": "c59973b2-d956-40a2-be3e-e743b2f541bd",
      "background_image" : null
    },
    {
      "title": "Mantra",
      "subtitle": "Meditative affirmations",
      "type": "folder",
      "id": "15",
      "color_primary": "#DEF3FF",
      "color_secondary": "#000000",
      "cover": "fdc3b09b-3ba4-4062-a72c-d91080a467f9",
      "background_image" : null
    }
 ]
}
```

## Attributes

**`data`** *array containing objects*

A list of packs, meant to be displayable to the user on the packs screen.

Child attributes:

- `object.id` *string*

    The pack ID. At the same time it's the related object's id.

    For type *folder*, *session*, *daily*, *article* it returns an ID.

    For type *url* it returns a web URL.

- `object.type` *string*

    The related object's type. Tells us what the pack links to. Can be folder, session, daily, article, url.

    Type `url` opens a webview.

- `object.title` *string*

    The pack title

- `object.subtitle` *string*

    The pack subtitle

- `object.cover` *string*

   Returns the cover image id. The cover image can be .PNG or .SVG. 

   The URL for the image is: `/assets/{{cover}}?download`

   Can be null or empty.

- `object.background_image` *string*

   Returns the background image id. The image image can be .PNG or .SVG. 

   The URL for the image is: `/assets/{{cover}}?download`

   Can be *null* or empty. 

   If *null*, *color_primary* takes over.

- `object.color_primary` *string*

   Always starts with `#`. Used as the pack background color .

- `object.color_secondary`** *string*

   Always starts with `#`. Used as the pack text color.