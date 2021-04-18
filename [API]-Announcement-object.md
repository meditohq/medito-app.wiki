Get the announcement object.

## Endpoint

**GET**  `/items/announcement`

## **Parameters**

N/A

## The announcement object

```json
{
  "data": {
    "icon": "ic_happyface",
    "color_primary": "#C2FFEC",
    "body": "This is the body\nthis is a new line",
    "button_label": "Read more",
    "button_type": "url",
    "button_path": "https://google.com",
    "timestamp": "2021-03-19T15:54:56Z",
    "id": "announcement"
  }
}
```

## Attributes

**`icon`** *string*

Returns the icon id (TBA - Contact us if needed). 

Can be `null` or `empty`. In this case, the announcement should display accordingly.

---

**`color_primary`** *string*

Always starts with `#`. Used for the icon and button background color.

---

**`body`** *string*

The announcement's body. Contains markdown.

---

**`button_label`** *string*

The button label. 

---

**`button_type`** *string*

Tells us what the button links to. Can be *folder*, *session*, *daily*, *article*, *url*. 

Type *url* opens a webview.

---

**`button_path`** *string*

Destination path.

For type *folder*, *session*, *daily*, *article* it returns an ID.

For type *url* it returns a web URL.

---

**`timestamp`** *string*

Timestamp of the latest announcement. It is used to display the most recent announcement.

---

**`id`** *number*

Unique identifier for the object.