Get the details of an article.

## Endpoint

**GET**  `/items/articles/:id`

## **Parameters**

N/A

## The article object

For article with **`id`** is `1`.

```json
{
  "data": {
    "id": 1,
    "title": "Updates",
		"subtitle": "Read about our latest news",
    "html": "<p>We have updated the app! <b>We hope you like it</b></p>"
  }
}
```

## Attributes

**`id`** *number*

Unique identifier for the object.

---

**`title`** *string*

The article’s title, meant to be displayable to the user. It is displayed when reading the article or whenever it is shown in a folder.

---

**`subtitle`** *string*

The session’s subtitle, meant to be displayable to users. It is displayed whenever it is shown in a folder. 
Can be `null` or `empty`

---

**`html`** *string*

The article's body, meant to be displayable to the user. It contains any sort of HTML tags.