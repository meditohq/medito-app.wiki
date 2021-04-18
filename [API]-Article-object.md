Get the details of an article.

## Endpoint

**GET**  `/items/articles/{{id}}`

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
    "body": "Loving Kindness (or 'Metta') meditation, involves directing warmth and positivity to ourselves and to others. This type of meditation cultivates a more compassionate and empathetic mindset, which has been shown to increase happiness, reduce stress and improve overall wellbeing, as well as enhancing our relationships with those around us.\n\n**Read more in the Medito blog**:\n- [A simple guide to Loving Kindness meditation](https://meditofoundation.org/blog/simple-guide-loving-kindness-meditation-mindfulness)"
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

**`body`** *string*

The article's body, meant to be displayable to the user. Contains markdown.