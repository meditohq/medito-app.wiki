Get a list of meditation courses.

## Endpoint

**GET**  `/items/courses`

## **Parameters**
N/A


## The courses object

```json
{
  "data": [
    {
      "title": "Learning to sit",
      "subtitle": "10 day course",
      "type": "folder",
      "id": "13",
      "cover": "623f9231-5043-4bde-8bf8-660bdcfcf273",
      "background_image": null,
      "color_primary": "#C2FFEC"
    },
    {
      "title": "Mindfulness",
      "subtitle": "10 day course",
      "type": "folder",
      "id": "4",
      "cover": "623f9231-5043-4bde-8bf8-660bdcfcf273",
      "background_image": "b89c161a-2c64-470c-bd3e-618b4f812074",
      "color_primary": "#C2FFEC"
    },
    {
      "title": "Deepen your practice",
      "subtitle": "10 day course",
      "type": "folder",
      "id": "11",
      "cover": "623f9231-5043-4bde-8bf8-660bdcfcf273",
      "background_image": "ff6bffa8-3b7a-44d8-a272-482fa03db574",
      "color_primary": "#C2FFEC"
    }
  ]
}
```

## Attributes

**`data`** *array containing objects*

A list of courses, meant to be displayable to the user on the home screen.

Child attributes:

- `object.title` *string*

    The course title

- `object.subtitle` *string*

    The course subtitle

- `object.type` *string*

    The related object's type. Tells us what the course links to. Can be folder, session, daily, article, url.

    Type *url* opens a webview.

- `object.id` *string*

    The course ID. At the same time it's the related object's id.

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