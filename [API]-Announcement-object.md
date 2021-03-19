Get the announcement object.

## Endpoint

**GET**  `/items/announcement`

## **Parameters**

N/A

## The announcement object

Folder with **`id`** is `22`.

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

Returns the icon id (TBA). 

Can be `null` or`empty`. In this case, the announcement should display accordingly.

---

**`color_primary`** *string*

Always starts with `#`. Used as a icon and button background color.

---

**`body`** *string*

The announcement's body. It contains HTML.

---

**`button_label`** *string*

The button label. 

---

**`button_type`** *string*

Tells us what the button links to. Can be *folder*, *session*, *daily*, *article*, *url*. 

Type *url* opens a webview.

---

**`button_path`** *string*

Content path.

For type *folder*, *session*, *daily*, *article* returns an ID.

For type *url* it retuns a web URL.

---

**`timestamp`** *string*

Timestamp of the latest announcement. It is used to display the most recent announcement.

---

**`id`** *number*

Unique identifier for the object.