Get a list of the different copy showing at the end of a session.

## Endpoint

**GET**  `/items/player_copy`

## **Parameters**

N/A

## The player copy object

```json
{
  "data": [
    {
      "id": 1,
      "title": "Well done for completing %n sessions!",
      "body": "Want to follow us on Twitter?",
      "button_icon": "ic_twitter",
      "button_label": "Follow @meditohq",
      "button_type": "url",
      "button_path": "https://twitter.com/meditoHQ"
    },
    {
      "id": 2,
      "title": "Well done for completing %n sessions!",
      "body": "Want to follow us on Instagram?",
      "button_icon": "ic_instagram",
      "button_label": "Follow @meditohq",
      "button_type": "url",
      "button_path": "https://www.instagram.com/meditohq/"
    }
  ]
}
```

## Attributes

**`data`** *array containing objects*

A list of copies, meant to be displayable randomly to the user after a session.

Child attributes:

- `object.id` *number*

    The copy ID.

- `object.title` *string*

    The copy title

- `object.body` *string*

    The copy body. It contains markdown.

- `object.button_icon` *string*

   Returns the icon id (TBA - Contact us if needed). 

- `object.button_label` *string*

   The button label. 

- `object.button_type` *string*

   Tells us what the button links to. Can be *folder*, *session*, *daily*, *article*, *url*. 

   Type *url* opens a webview.

- `object.button_path` *string*

   Button path.

   For type *folder*, *session*, *daily*, *article* it returns an ID.

   For type *url* it returns a web URL.
