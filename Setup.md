## Docker

- Create a custom thunder-server-setup folder and change into it
- Download [docker-compose.yml](https://github.com/Thunderklaud/thunder-server/raw/master/docker-compose.yml) from the repository (and customize)
- Start the server with `docker compose up`, copy the generated JWT secret and press `CTRL+C` to stop it
- Use the wiki [Configuration](Configuration) article to customize the default server options

### Start server
```
docker compose up -d
```

### Stop server
```
docker compose down
```

### Update server
```
docker compose pull
```

## Manual - Administrator
- Download latest release file and run the thunderserver executable
- use `--help` to get more cli command options

## Manual - Developer
### Requirements
- git
- cargo
- rustc

### Steps
- Clone repository `git clone https://github.com/Thunderklaud/thunder-server`
- `cd thunder-server`
- `cargo build`
- the built executable should be in the `target` folder
