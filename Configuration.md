The server can be run with some limited configurations options on cli.
- Run the server executable with `--help` to get more cli command options

# Configuration options

| Environment | Configuration file | Production default | Description |
| ----------- | ------------------ | ------- | ----------- |
| APP_APP_VERBOSE | app_name | "Thunderklaud" | Name of the cloud server (unused at the moment) |
| APP_VERBOSE | verbose | 0 | Set tracing verbosity level (warn=0, info=1, debug=2, trace=3) |
| APP_DEBUG | debug | false | Use debug mode (true, false) (unused at the moment) |
| APP_ENABLE_PUBLIC_REGISTRATION | enable_public_registration | false | Decide if the registration api is public or admin only (true, false) |
| APP_ALLOWED_CORS_ORIGINS | allowed_cors_origins | [] | Add cors header for custom origins added as string to the list (like ["example.com","foo.com"]) |
| APP_JWT_SECRET | jwt_secret | "" | Set a persistent JWT secret used for user authentication |
| APP_UPLOAD_PATH | upload_path | "/tmp/thunderstorage" | Set the filesystem path where uploaded files should be stored at (consider right permissions) |
|  |  |  |  |
|  |  | [server] |  |
| APP_SERVER.PORT | port | "8080" | TCP port to which the server will be bint |
| APP_SERVER.ADDRESS | address | "localhost" | IP address to which the server will be bint (like "0.0.0.0") |
| APP_SERVER.URL | url | "http://localhost:8080" | Public Thunderklaud url (like "https://mycloud.io") (unused at the moment) |
|  |  |  |  |
|  |  | [database] |  |
| APP_DATABASE.URL | url | "mongodb://localhost:27017" | MongoDB uri like "mongodb://user:password@host:port" |
| APP_DATABASE.NAME | name | "thunder" | Name of the schema where the collections should be stored in |
