$$\textcolor{red}{\text{API v1 is still in the construction phase - everything could change!}}$$

Request and response data are **always JSON formatted!**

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

Response
```
'result'   => '{insertedId.$oid} || null',
'status'   => 'boolean',
'error'    => 'string'
```

#### POST /v1/user/login

Request
```
'email'     => 'required|string',
'pw_hash'   => 'required|string'
```

## API with authentication