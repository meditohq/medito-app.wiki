Get the daily message object.

## Endpoint

**GET**  `/items/daily_message`

## **Parameters**

N/A

## The announcement object

```json
{
    "data": {
        "title": "Today's Quote",
        "body": "hello this is a quote"
    }
}
```

## Attributes

**`title`** *string*

The title of the message.

---

**`body`** *string*

The body of the message. Contains markdown.
