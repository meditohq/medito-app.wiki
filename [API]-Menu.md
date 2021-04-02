Get the menu items.

## Endpoint

**GET**  `/items/menu`

## **Parameters**
N/A


## The menu object

```json
{
  "data": [
    {
      "item_label": "Resources",
      "item_type": "folder",
      "item_path": "12"
    },
    {
      "item_label": "Donate",
      "item_type": "url",
      "item_path": "https://meditofoundation.org/donate"
    },
    {
      "item_label": "About us",
      "item_type": "article",
      "item_path": "16"
    }
  ]
}
```

## Attributes

**`data`** *array containing objects*

A list of menu items, meant to be displayable to the user in the dropdown menu.

Child attributes:

- `object.item_label` *string*

    The item label

- `object.item_type` *string*

   Tells us what the item links to. Can be *folder*, *session*, *daily*, *article*, *url*. 

   Type *url* opens a webview.

- `object.item_path` *string*

   Destination path.

   For type *folder*, *session*, *daily*, *article* it returns an ID.

   For type *url* it returns a web URL.