(this needs to be re-written)

The folder, packs and announcement objects relate to other objects. 

In the response, you get all the information you need to reach the related objects.

Below we list all the different types and their related calls.



| Type          | Call                        |
| ------------- |:---------------------------:|
| folder        | /items/folders/{{id}}       |
| session       | /items/sessions/{{id}}      |
| daily         | /items/dailies/{{id}}       |
| article       | /items/articles/{{id}}      |





# Examples

## type: "folder"

(or `"button_type": "folder"` for the announcement and player copy)

**GET**  `/items/folders/{{id}}`

### Example

Response:

```
      {
        "item": {
          "id": 22,
          "type": "folder",
          "title": "Sounds",
          "subtitle": "For meditative ambience"
        }
      }
```
To reach the folder:
**GET**  `/items/folders/22`


## type: "session"

(or `"button_type": "session"` for the announcement and player cop)

**GET**  `/items/sessions/{{id}}`

### Example

Response:

```
      {
        "item": {
          "id": 155,
          "type": "session",
          "title": "Meditation timer",
          "subtitle": "For unguided meditation"
        }
      }
```
To reach the session:
**GET**  `/items/sessions/155`


## type: "daily"

(or `"button_type": "daily"` for the announcement and player cop)

**GET**  `/items/dailies/{{id}}`

### Example

Response:

```
   {
        "item": {
          "id": 1,
          "type": "daily",
          "title": "Daily meditation",
          "subtitle": "A new session each day"
        }
   }
```
To reach the session:
**GET**  `/items/dailies/1`


## type: "article"

(or `"button_type": "article"` for the announcement and player cop)

**GET**  `/items/articles/{{id}}`

### Example

Response:

```
      {
        "item": {
          "id": 16,
          "type": "article",
          "title": "Support Us",
          "subtitle": "We need your help"
        }
      }
```
To reach the session:
**GET**  `/items/articles/16`
