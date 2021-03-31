[WIP]

Get a list of all background sounds.

## Endpoint

**GET**  `/items/background_sounds`

## **Parameters**
**ⓘ Parameters are mandatory**

`?fields=*,file.id,file.length&sort=sort,position`

## The background sounds object

```json
{
  "data": [
    {
      "id": 1,
      "name": "Peaceful Moment",
      "file": {
        "id": "21ecb52b-bb6f-41ed-a8cd-1a16ee947271",
        "length": "00:15:00"
      }
    },
    {
      "id": 2,
      "name": "Rainy Day",
      "file": {
        "id": "03936414-659c-461e-925c-fd19bb1d8c03",
        "length": "00:15:00"
      }
    },
    {
      "id": 3,
      "name": "River",
      "file": {
        "id": "ee6daa2c-ed65-4281-acc6-cb76bbf39595",
        "length": "00:15:00"
      }
    }
  ]
}
```

## Attributes

**`data`** *array containing objects*

A list of background sounds, meant to be displayable to the user on the session's settings screen.

Child attributes:

- `object.id` *number*

    The background sound ID.

- `object.name` *string*

    The background sound name.

- `object.file` *array containing objects*

   Audio file attributes.

   Child attributes:

   - ` file.id` *number*

      The file ID.

      The URL to access the file is:

      /assets/{{file.id}}?download

    - `file.length` *string*

      The length of the file. Always in the HH:MM:SS format
