Get the details and items of a folder.

## Endpoint

**GET**  `/items/folders/:id`

## **Parameters**

?fields=*,*,items.item:folders.id,items.item:folders.type,items.item:folders.title,items.item:folders.subtitle,items.item:sessions.id,items.item:sessions.type,items.item:sessions.title,items.item:sessions.subtitle,items.item:dailies.id,items.item:dailies.type,items.item:dailies.title,items.item:dailies.subtitle,items.item:articles.id,items.item:articles.type,items.item:articles.title,items.item:articles.subtitle&deep[items][_sort]=position

## The folder object

Folder with **`id`** is `22`.

```json
{
  "data": {
    "id": 22,
    "title": "Sounds",
    "subtitle": "For meditative ambience",
    "cover": "71c4f70f-138d-43f6-8af1-245b4c95d679",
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

The folder’s title, meant to be displayable to users. It is displayed whenever it is shown in another folder or at on the Packs screen.

---

**`subtitle`** *string*

The folder’s subtitle, meant to be displayable to users. It is displayed whenever it is shown in another folder or at on the Packs screen.
Can be `null` or`empty`

---

**`cover`** *string*

The folder’s cover image. 

Returns the id of the PNG or SVG image. To retrieve the image you can format the URL this way:

DOMAIN/assets/cover id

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