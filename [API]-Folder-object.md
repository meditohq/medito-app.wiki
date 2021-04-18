Get the details and items of a folder.

## Endpoint

**GET**  `/items/folders/{{id}}`

## **Parameters**
**ⓘ Parameters are mandatory**

`?fields=*,items.item:folders.id,items.item:folders.type,items.item:folders.title,items.item:folders.subtitle,items.item:sessions.id,items.item:sessions.type,items.item:sessions.title,items.item:sessions.subtitle,items.item:sessions.old_id,items.item:dailies.id,items.item:dailies.type,items.item:dailies.title,items.item:dailies.subtitle,items.item:articles.id,items.item:articles.type,items.item:articles.title,items.item:articles.subtitle&deep[items][_sort]=position`

## The folder object

Folder with **`id`** is `22`.

```json
{
  "data": {
    "id": 22,
    "title": "Stress & Anxiety",
    "subtitle": "Overcome negative emotions",
    "cover": "89264fb0-cbe3-471a-b1e7-7143739fc699",
    "background_image": null,
    "color_primary": "#FEF5C7",
    "description": "Mindfulness meditation can help us deal with stress & anxiety by transforming the way we actually experience them, diminishing their power over us.",
    "items": [
      {
        "item": {
          "id": 2,
          "type": "folder",
          "title": "Ambient nature sounds",
          "subtitle": null
        }
      },
      {
        "item": {
          "id": 75,
          "type": "session",
          "title": "Warm Roots",
          "subtitle": "12 min. This Is Not a Brand"
        }
      },
      {
        "item": {
          "id": 76,
          "type": "session",
          "title": "Stress Melt",
          "subtitle": "5 - 60 min. Chris Collins"
        }
      },
      {
        "item": {
          "id": 77,
          "type": "session",
          "title": "Cor(e)",
          "subtitle": "15 min. This Is Not a Brand"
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

The folder’s title, meant to be displayable to users. It is displayed whenever it is shown in another folder.

---

**`description`** *string*

The folder's description, meant to be displayable to users in the folder's header. It contains markdown. 
Can be `null` or `empty`

---

**`cover`** *string*

Returns the cover image id. The cover image can be .PNG or .SVG. 

The URL for the image is:
 
`/assets/{{cover}}?download`

---

**`background_image`** *string* {WIP}

Returns the background image id to display as a background for the cover image. The image image can be .PNG or .SVG. 

The URL for the image is: `/assets/{{cover}}?download`

Can be *null* or empty. 

If *null*, *color_primary* takes over.

---

**`color_primary`** *string*

Always starts with `#`. Used as a gradient color in the folder's header & as a cover box background color.

---

**`items`** *array containing objects*

A list of items present in the folder, meant to be displayable to the user on the folder's screen.

Child attributes:

- `items.item.id` *number*

    The item ID

- `items.item.type` *string*

    The item type. Can be *folder*, *session*, *daily*, *article*.

- `items.item.title` *string*

    The item title

- `items.item.subtitle` *string*

    The item subtitle