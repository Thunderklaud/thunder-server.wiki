$$\textcolor{red}{\text{API v1 is still in the construction phase - everything could change!}}$$

Request body data should be **always JSON formatted!**

Responses with HTTP 200 are empty or JSON.

Error responses should contain the error message as text body.


## API without authentication

### user

#### POST /v1/user/registration

Request
```
'firstname'   => 'required|string',
'lastname'    => 'required|string',
'email'       => 'required|string',
'pw_hash'     => 'required|string',
```

Example response 200
```json
{
  "insertedId": {
    "$oid": "......"
  }
}
```

#### POST /v1/user/login

Request
```
'email'     => 'required|string',
'pw_hash'   => 'required|string'
```

Example response 200
```json
{
  "jwt": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJleHAiOjE2Njg3NzkzNjMsImlhdCI6MTY2ODc3NTc2Mywic3ViIjoiNjM3NzdkYjJkZDRhNGU2MjQ5NDA5ODFjIiwidGh1bmRlcl9yb290X2Rpcl9pZCI6eyIkb2lkIjoiNjM3NzdkYjJkZDRhNGU2MjQ5NDA5ODFmIn19.OcN82xTHF109FgmDA-DIIbIy5uIJkGZ85yGFWiB_TtEQtL8vfJy_IbMAATMd4YjkcyWGf7B-k0GqrM61z1Cf7A"
}
```

## API with authentication

Authentication is dependent on a Bearer token (the JWT) sent as an Authorization header.

#### GET /v1/user/test

Example response 200
```json
{
  "session_info": {"jwt": "...", "claims": {}},
  "email": "foo@bert.com"
}
```


#### POST /v1/user/logout (old)

Example response 200
```json
{
  "status": true
}
```

### directory

#### POST /v1/data/directory

Creates a new directory within the directory with the `parent_id`. By default it is the root directory.

You can set a custom parent directory by setting `parent_id`.

Request
```
'name'        => 'required|string',
'parent_id'   => 'string || null',
```

Example response 200
```json
{
  "insertedId": {
    "$oid": "......"
  }
}
```

#### PATCH /v1/data/directory

Endpoint to edit a directory with the given `id`.

Rename the directory by adding the optional `name` field to the request body.

Move the directory into a parent directory by adding the optional `parent_id` field to the request body.

Set `parent_id` to an empty string if it should be moved to the root directory.

Request
```
'id'          => 'required|string',
'name'        => 'string || null',
'parent_id'   => 'string || null',
```

Response 200 (empty)
```
```

#### GET /v1/data/directory

Request
```
'id'       => 'string || null',
```

Example response 200
```json
{
  "dirs": [
    {
       "id": {
           "$oid": "636e7c5ff0feb145084ab214"
       },
       "name": "Documents"
    }
  ]
}
```

### file

#### PUT /v1/data/file

Takes a PUT request with `multipart/form-data` content type and puts the files into a defined directory.
Set the destination directory with the query parameter `directory` and provide the directory oid as string.

Request body
```
'file'        => 'required|File',
'file'        => 'optional|File',
'file'        => 'optional|File',
...
```

Example response 200
```json
[
  {
    "parent_id": {
      "$oid": "63777db2dd4a4e624940981f"
    },
    "user_id": {
      "$oid": "63777db2dd4a4e624940981c"
    },
    "uuid": "dcbc8524-0e0a-4cda-8a96-ca6ed88e07f7",
    "hash": "",
    "mime": "text/plain",
    "name": "example.txt",
    "finished": true,
    "creation_date": {
      "$date": {
        "$numberLong": "1669836949505"
      }
    }
  }
]
```

#### DELETE /v1/data/file

Set the directory oid as `directory` and file uuid as `uuid` request query param to delete the file.

Request query parameters
```
'uuid'       => 'string',
'directory'  => 'string',
```

Response 200 (empty)
```
```

#### GET /v1/data/download/file

Set the directory oid as `directory` and file uuid as `uuid` request query param to get a direct file download stream.

Request query parameters
```
'uuid'       => 'string',
'directory'  => 'string',
```

