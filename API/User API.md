# User API

The User API allows user management.

## Create User [not authenticated]

`POST /api/user`

### Sample Request Body

	{
		"username": "foo",
		"password": "bar"
	}

### Sample Response Body

	{
		"_id": "54b9cdd769ee1b198af494cd",
		"username": "foo"
	}

## View Current User

`GET /api/user`

### Sample Response Body

	{
		"_id": "54b9cdd769ee1b198af494cd",
		"username": "foo"
	}

## Update Password

`PUT /api/user/password`

### Sample Request Body

	{
		"currentPassword": "bar",
		"newPassword": "baz"
	}

### Sample Response Body

	{
		"_id": "54b9cdd769ee1b198af494cd",
		"username": "foo"
	}