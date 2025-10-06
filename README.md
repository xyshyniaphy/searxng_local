# searxng-docker

Create a local-only SearXNG instance in five minutes using Docker.

## What is included?

| Name                                          | Description                                                    | Docker image                                                                 |
|-----------------------------------------------|----------------------------------------------------------------|------------------------------------------------------------------------------|
| [SearXNG](https://github.com/searxng/searxng) | SearXNG by itself                                              | [docker.io/searxng/searxng:latest](https://hub.docker.com/r/searxng/searxng) |
| [Valkey](https://github.com/valkey-io/valkey) | In-memory database                                             | [docker.io/valkey/valkey:8-alpine](https://hub.docker.com/r/valkey/valkey)   |

## Configuration

Configuration files for SearXNG, including `settings.yml` and `limiter.toml`, are located in the `searxng/` directory. You should edit these files to customize your instance.

## How to use it

This setup is intended for local use or behind your own reverse proxy.

1. [Install docker](https://docs.docker.com/install/)
2. Get searxng-docker

```shell
cd /usr/local
git clone https://github.com/searxng/searxng-docker.git
cd searxng-docker
```

3. Generate the secret key for `searxng/settings.yml`:
   ```shell
   sed -i "s|ultrasecretkey|$(openssl rand -hex 32)|g" searxng/settings.yml
   ```
   On a Mac:
   ```shell
   sed -i '' "s|ultrasecretkey|$(openssl rand -hex 32)|g" searxng/settings.yml
   ```

4. Review and edit the configuration files in the `searxng/` directory according to your needs.

5. Run SearXNG in the background:
   ```shell
   docker compose up -d
   ```
   SearXNG will be accessible on the port defined in `docker-compose.yaml` (default is 8080).

> [!NOTE]
> Windows users can use the following powershell script to generate the secret key:
> ```powershell
> $randomBytes = New-Object byte[] 32
> (New-Object Security.Cryptography.RNGCryptoServiceProvider).GetBytes($randomBytes)
> $secretKey = -join ($randomBytes | ForEach-Object { "{0:x2}" -f $_ })
> (Get-Content searxng/settings.yml) -replace 'ultrasecretkey', $secretKey | Set-Content searxng/settings.yml
> ```

## Troubleshooting - How to access the logs

To access the logs from all the containers use: `docker compose logs -f`.

To access the logs of one specific container:

- SearXNG: `docker compose logs -f searxng`
- Valkey: `docker compose logs -f redis`

> [!NOTE]
> You can change the port `searxng` listens on inside the docker container (e.g. if you want to operate in `host`
> network mode) with the `BIND_ADDRESS` environment variable (defaults to `[::]:8080`). The environment variable can be
> set directly inside `docker-compose.yaml`.

### Start SearXNG with systemd

You can skip this step if you don't use systemd.

1. Copy the service template file:
   ```sh
   cp searxng-docker.service.template searxng-docker.service
   ```

2. Edit the content of ```WorkingDirectory``` in the ```searxng-docker.service``` file (only if the installation path is
   different from ```/usr/local/searxng-docker```)

3. Enable the service:
   ```sh
   systemctl enable $(pwd)/searxng-docker.service
   ```

4. Start the service:
   ```sh
   systemctl start searxng-docker.service
   ```

**Note:** Ensure the service file path matches your installation directory before enabling it.

## Multi Architecture Docker images

Supported architecture:

- amd64
- arm64
- arm/v7

## How to update ?

To update the SearXNG stack:

```sh
git pull
docker compose pull
docker compose up -d
```

Or the old way (with the old docker-compose version):

```sh
git pull
docker-compose pull
docker-compose up -d
```