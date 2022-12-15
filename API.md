$$\textcolor{red}{\text{API v1 is still in the construction phase - everything could change!}}$$

Request body data should be **always JSON formatted!**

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

### user

Authentication is dependent on a Bearer token (the JWT) sent as an Authorization header.

#### GET /v1/user/test

Example response 200
```json
{
  "session_info": {"jwt": "...", "claims": {}},
  "email": "foo@bert.com"
}
```


#### POST /v1/user/logout

Example response 200
```json
{
  "status": true
}
```

#### GET /v1/user/syncstate

Set the timestamp (with milliseconds, e.g. 1670746365638) as `since` request query param to get the latest syncstate since (including) the date of the timestamp.

Read more about how to use the [SyncState Feature](../SyncState).

Request query parameters
```
'since'       => 'number',
```

Example response 200
```json
[
  {
    "_id": {
      "$oid": "6395912999dc660931771add"
    },
    "user_id": {
      "$oid": "6395839b85ae29ff94af4129"
    },
    "corresponding_id": {
      "$oid": "639590fd99dc660931771ad0"
    },
    "corresponding_parent_id": {
      "$oid": "6395839b85ae29ff94af412e"
    },
    "type": "Directory",
    "action": "rename",
    "creation_date": {
      "$date": {
        "$numberLong": "1670746409040"
      }
    }
  },
]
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

#### DELETE /v1/data/directory

Set the directory id as `id` request query param to delete the directory and all items in it.

Request query parameters
```
'id'       => 'string',
```

Response 200 (empty)
```
```

#### GET /v1/data/directory

Request query parameters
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
    },
  ],
  "files": [
    {
      "_id": {
        "$oid": "63910b7489ff8c0c010d4636"
      },
      "parent_id": {
        "$oid": "6391071189ff8c0c010d4601"
      },
      "user_id": {
        "$oid": "639106bc89ff8c0c010d45f0"
      },
      "uuid": "105d84f1-9b06-4230-88c2-2c07f6d2798e",
      "hash": "",
      "mime": "text/plain",
      "name": "example.txt",
      "finished": true,
      "creation_date": {
        "$date": {
          "$numberLong": "1670450036528"
        }
      }
    },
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
    "_id": {
      "$oid": "63910b7489ff8c0c010d4636"
    },
    "parent_id": {
      "$oid": "6391071189ff8c0c010d4601"
    },
    "user_id": {
      "$oid": "639106bc89ff8c0c010d45f0"
    },
    "uuid": "105d84f1-9b06-4230-88c2-2c07f6d2798e",
    "hash": "",
    "mime": "text/plain",
    "name": "example.txt",
    "finished": true,
    "creation_date": {
      "$date": {
        "$numberLong": "1670450036528"
      }
    }
  },
]
```

#### PATCH /v1/data/file

Endpoint to edit a file with the given `uuid`.

Rename the file by adding the optional `new_name` field to the request body.

Move the file into an other directory by adding the optional `new_directory` field containing the `parent_id` to the request body.

Request
```
'uuid'           => 'required|string',
'new_name        => 'string || null',
'new_directory'  => 'string || null',
```

Response 200 (empty)
```
```

#### DELETE /v1/data/file

Set the file uuid as `uuid` request query param to delete the file.

Request query parameters
```
'uuid'       => 'string',
```

Response 200 (empty)
```
```

#### GET /v1/data/download/file

Set the file uuid as `uuid` request query param to get a direct file download stream.

Request query parameters
```
'uuid'       => 'string',
```

Response 200 (file stream)
