## Lists subsystem

### Create a new list

#### POST /lists/

##### _request body_

```json
{
	"name": "Monday Goals",
	"recurring_deadline": "18:30:00"
}
```

##### _response (200)_
```json
{
	"message": "created a list"
}
```

### Get all lists

#### GET /lists/

##### _response (200)_
```json
{
  "lists": [
    {
      "name": "Test List",
      "recurring_deadline": "10:00:00"
    },
    {
      "name": "Test List",
      "recurring_deadline": "10:00:00"
    }
  ]
}
```

### Delete a list

#### DELETE /lists/{listId}

##### _response (200)_
```json
{
  "message": "List deleted"
}
```