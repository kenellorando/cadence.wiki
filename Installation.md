# Installation Methods
## Method 1: `./install.sh`
The simplest, fastest method to install Cadence is to use the `./install.sh` script. All regular users are advised to install this way. The script will convert example configuration files to live ones, prompt you for necessary variables, and modify the configs accordingly.

Note that after you clone or fork the Cadence repository, you may need to change the file permissions on the installation script:
```
chmod +x install.sh
```

Once this is done, simply run the script:
```
./install.sh
```

This will launch an interactive series of prompts that will ask you for configuration data. The prompts explain the required input and provide examples. The Cadence stack will automatically launch after the last prompt is provided.

After you initially install, you can simply run `docker compose up` without needing to use the script again. You may still run `install.sh` at any time again to reconfigure.

## Method 2: Manual Installation
If you don't want to use the script or are unable to use it, you can still manually execute the same steps that the script performs.

### Requirements
1. You must have [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/) installed.

### Installation
1. You must first create a copy of every file in the `config/` directory, removing the `.example` extension from each file.
2. Edit `config/cadence.env`
   1. Change all instances of `hackme` to a new password.
   2. Set `CSERVER_MUSIC_DIR` to an absolute path which contains music files (`.mp3`, `.flac`) for play. The target is not recursively searched.
   3. Set `CSERVER_REQRATELIMIT` to an integer that sets the song request cooldown period in seconds. Set this value to `0` to disable rate limiting.
3. Edit `config/icecast.xml`
   1. Change all instances of `hackme` to a new password.
   2. Set the `<hostname>` value to a URL you expect your audience to connect to. This value is what is set in the UI's stream source. This may be a DNS name or a public or private IP address. You can leave the default value `localhost` if your radio is meant to be accessible locally only.
4. Edit `config/liquidsoap.liq`
   1. Change all instances of `hackme` to a new password.
   2. If you changed `CSERVER_MUSIC_DIR` in step 1, change any instances of the default value `/music/` to match it here.
5. Edit `docker-compose.yml`
   1. If you changed `CSERVER_MUSIC_DIR` in step 1, change any instances of the `Volumes` defined, replacing `/music:/music` with `/YOURDIR:/music`.
6. (_Optional_) Edit `config/nginx.conf`
   1. For advanced users deploying Cadence to a server with DNS, Cadence ships with a reverse proxy that can forward requests based on domain-name to backend services. Simply configure the `server_name` values with your domain names. The stream server domain should match the value you set in step 2.
7. `docker compose up`

## Method 3: Kubernetes
It is possible to deploy Cadence to a Kubernetes cluster, without using Docker Compose at all. Further instructions may be found in [cadence-k8s](https://github.com/kenellorando/cadence-k8s).