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

Response
```
'result'   => 'LoginResponse || null',
'status'   => 'boolean',
'error'    => 'string'
```

> LoginResponse example data
> ```json
> {
>   "jwt": "eyJ0eXAiOiJKV1QiLCJhbGciOiJFZERTQSJ9.eyJleHAiOjE2Njc3NTc3MjEsImlhdCI6MTY2Nzc1NDEyMSwic3ViIjoiNjM2N2JmYzBmZThlMGFkZjY4NmQ0MjMwIn0.AAk3vy0s_aLvUYYIA6vU5VIze742oIlnaida2RFY4a7SdH8726Eaa83Qp7NQ6PntlaR0LHL07lA2Qn31l5QFBA",
>   "claims": {
>     "exp": 1667757721,
>     "iat": 1667754121,
>     "sub": "6367bfc0fe8e0adf686d4230"
>   }
> }
> ```

## API with authentication

Authentication is dependent on a Bearer token (the JWT) sent as an Authorization header.

#### GET /v1/user/test

Response
```
'result'   => 'TestResponse || null',
'status'   => 'boolean',
'error'    => 'string'
```

> TestResponse example data
> ```json
> {
>   "session_info": LoginResponse,
>   "email": "foo@bert.com"
> }
> ```

#### POST /v1/user/logout

Response
```
'status'   => 'boolean',
'error'    => 'string'
```

