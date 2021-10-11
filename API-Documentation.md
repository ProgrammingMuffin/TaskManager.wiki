### Lists subsystem

- #### Create a new list

##### POST /lists/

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