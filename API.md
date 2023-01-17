$$\textcolor{red}{\text{API v1 is still in the construction phase - everything could change!}}$$

Request body data should be **always empty, JSON formatted or a file stream!**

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

Read more about how to use the [SyncState Feature](SyncState).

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

#### GET /v1/user/shares

Get information about all shares for the current user.

Example response 200
```json
[
  {
    "_id": {
      "$oid": "63bc6674c031c4c7f03ba2a5"
    },
    "user_id": {
      "$oid": "63bc65afc031c4c7f03ba279"
    },
    "corresponding_id": {
      "$oid": "63bc6605c031c4c7f03ba29a"
    },
    "type": "File",
    "label": "share pixel to team",
    "max_dl_count": 20,
    "current_dl_count": 2,
    "valid_until": null,
    "creation_date": {
      "$date": {
        "$numberLong": "1673291380308"
      }
    }
  }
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
       "child_dir_count": 1,
       "child_file_count": 2,
       "creation_date_ts": 1673292253160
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

#### GET /v1/data/download/directory

Set the directory id as `id` request query param to get a direct file download stream with all child elements packed as archive.
The default archive type `tar` can be changed using the `archive` query parameter with a value out of (`tar`,`tar.gz`,`zip`).

Request query parameters
```
'id'         => 'string',
'archive'    => 'string || null'
```

Response 200 (file stream)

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
It can optionally be packed as archive (`tar`,`tar.gz`,`zip`).

Request query parameters
```
'uuid'       => 'string',
'archive'    => 'string || null'
```

Response 200 (file stream)

### share

#### GET /v1/share

Get information about a share identified by it's `id`.

Request query parameters
```
'id'       => 'string',
```

Example response 200
```json
{
  "_id": {
    "$oid": "63bc6674c031c4c7f03ba2a5"
  },
  "user_id": {
    "$oid": "63bc65afc031c4c7f03ba279"
  },
  "corresponding_id": {
    "$oid": "63bc6605c031c4c7f03ba29a"
  },
  "type": "File",
  "label": "share pixel to team",
  "max_dl_count": 20,
  "current_dl_count": 2,
  "valid_until": null,
  "creation_date": {
    "$date": {
      "$numberLong": "1673291380308"
    }
  }
}
```

#### GET /v1/share/file

Get information about all shares for a file by it's `uuid`.

Request query parameters
```
'uuid'       => 'string',
```

Example response 200
```json
[
  {
    "_id": {
      "$oid": "63bc6674c031c4c7f03ba2a5"
    },
    "user_id": {
      "$oid": "63bc65afc031c4c7f03ba279"
    },
    "corresponding_id": {
      "$oid": "63bc6605c031c4c7f03ba29a"
    },
    "type": "File",
    "label": "share pixel to team",
    "max_dl_count": 20,
    "current_dl_count": 2,
    "valid_until": null,
    "creation_date": {
      "$date": {
        "$numberLong": "1673291380308"
      }
    }
  }
]
```

#### GET /v1/share/directory

Get information about all shares for a directory by it's `id`.

Request query parameters
```
'id'       => 'string',
```

Example response 200
```json
[
  {
    "_id": {
      "$oid": "63bc6674c031c4c7f03ba2a5"
    },
    "user_id": {
      "$oid": "63bc65afc031c4c7f03ba279"
    },
    "corresponding_id": {
      "$oid": "63bc6605c031c4c7f03ba29a"
    },
    "type": "Directory",
    "label": "share document dir to team",
    "max_dl_count": 20,
    "current_dl_count": 2,
    "valid_until": null,
    "creation_date": {
      "$date": {
        "$numberLong": "1673291380308"
      }
    }
  }
]
```

#### GET /v1/share/download

Download a share identified by it's `id`.
If the download should be packed as an archive, add `archive` to the request and use one of these as value: (`tar`,`tar.gz`,`zip`).
The default archive type is `tar`.
Directory shares will always be packed as an archive for download.

Request query parameters
```
'id'       => 'string',
'archive'  => 'string || null'
```

Response 200 (file stream)

#### DELETE /v1/share

Delete a share identified by it's `id`.

Request query parameters
```
'id'       => 'string',
```

Response 200 (empty)
```
```

#### POST /v1/share/file

Share an already existing file identified by it's `uuid`.

If one or both limitations (max_dl_count, valid_until) triggers, the share download is denied, but not deleted automatically.

If `valid_until` should be used, it requires a timestamp (with milliseconds, e.g. 1670746365638).

Request
```
'uuid'          => 'required|string',
'label'         => 'required|string',
'max_dl_count'  => 'u32 || null',
'valid_until'   => 'i64 || null',
```

Example response 200
```json
{
  "$oid": "63bc6a1051c44ecb9845939a"
}
```

#### POST /v1/share/directory

Share an already existing directory identified by it's `id`.

If one or both limitations (max_dl_count, valid_until) triggers, the share download is denied, but not deleted automatically.

If `valid_until` should be used, it requires a timestamp (with milliseconds, e.g. 1670746365638).

Request
```
'id'            => 'required|string',
'label'         => 'required|string',
'max_dl_count'  => 'u32 || null',
'valid_until'   => 'i64 || null',
```

Example response 200
```json
{
  "$oid": "63bc6a1051c44ecb9845939a"
}
```

