Get a list of shortcuts.

## Endpoint

**GET**  `/items/shortcuts`

## **Parameters**
N/A


## The shortcuts object

```json
{
  "data": [
    {
      "title": "Sleep",
      "type": "folder",
      "id": "33",
      "cover": "39a8c242-8019-4418-ba73-0f642638bf8c",
      "background_image": "da85aa3b-b59d-4b1e-b8a2-748120f5140d",
      "color_primary": "#343B43"
    },
    {
      "title": "Emergency",
      "type": "folder",
      "id": "7",
      "cover": "e8157182-7467-49f7-8b56-0899b7fb81d8",
      "background_image": "628b9112-9fb9-41ec-a627-18f10ef1714e",
      "color_primary": "#C1E5D2"
    },
    {
      "title": "Timer",
      "type": "session",
      "id": "155",
      "cover": "118a09cb-b9c9-460d-b5eb-a116fe309fac",
      "background_image": "08b73e5a-0e23-4d99-bb5f-20cbd0202225",
      "color_primary": "#FCE9E9"
    },
    {
      "title": "Daily Meditation",
      "type": "daily",
      "id": "3",
      "cover": "1a53a6d5-7558-49d8-8c3f-ad0cc5d8f3ca",
      "background_image": null,
      "color_primary": "#FFD6C2"
    }
  ]
}
```

## Attributes

**`data`** *array containing objects*

A list of shortcuts, meant to be displayable to the user at the top of the home screen.

Child attributes:

- `object.title` *string*

    The shortcut title

- `object.type` *string*

    The related object's type. Tells us what the shortcut links to. Can be folder, session, daily, article, url.

    Type *url* opens a webview.

- `object.id` *string*

    The shortcut ID. At the same time it's the related object's id.

    For type *folder*, *session*, *daily*, *article*, it returns an ID.

    For type *url* it returns a web URL.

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

   Always starts with `#`. Used as the background color.