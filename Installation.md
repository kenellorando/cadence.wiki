**This page describes various methods for installing and deploying a Cadence Radio `5.x` stack.**

# Method 1: Scripted Install [Recommended]
The recommended way to install Cadence is to use the `./install.sh` script. All regular users are advised to install this way because it simplifies and semi-automates the configuration process.

It converts the `.example` configuration files and Docker Compose file into live ones, prompts you for necessary variables, and modifies everything accordingly.


## Requirements
You must have [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/) installed.

## Installation
Simply give execute permissions to the script and run:
```
chmod +x install.sh
./install.sh
```

### Interactive Prompt Guide
The script will launch an interactive series of prompts that will ask you for configuration data. The Cadence stack will automatically launch after the last prompt is provided.

1. `Music Directory Target` -- The absolute path (meaning the full path starting with a `/`) of an accessible directory containing audio files such as `.mp3` or `.flac`. For simplicity, I typically create a directory at the root of the system called `/music`, store my music files in there, and provide the value `/music`.
2. `Stream Host Address` -- The stream host address of Cadence Icecast. You can think of this value as the address that the audio *stream* services will be hosted on. It is different from the *web* address. To help illustrate what this means, here is an example: I own the cadenceradio.com domain. The demo site cadenceradio.com hosts the UI service, but I've also set up a subdomain stream.cadenceradio.com to host the audio service. Therefore, I provide the value `stream.cadenceradio.com` here. If you are only planning on streaming internally, on your own system or private network, you can use the internal IP address of your system appended by `:8000`, such as `192.168.0.10:8000`.
3. `Rate Limiter Timeout` -- The timeout in seconds that prevents a radio listener from a singular IP address from making a song request in the same timeframe. This is meant to help prevent anyone from requesting the same song a hundred times, clogging the request queue. You can set this to `0` if you don't want a rate limiter enabled.
4. `Radio Service Password` -- A password set that allows your Cadence stream and source services to talk to each other. This can be anything. Your input is hidden as you type.
5. `Domain Names` -- Advanced Users Only: If you are bringing your own DNS names, you can provide them here and the script will automatically configure an nginx reverse proxy to route traffic hitting the server to the correct service. The first prompt is for a stream domain, which should be the same value in #2 if you set one there. The second prompt is the domain that you expect to host your radio UI. In my case, I provide `stream.cadenceradio.com` for the first and `cadenceradio.com` for the second. If you don't want to use the provided reverse proxy, you can leave this blank. If you have no idea what any of this means, leave this blank.

### Post Installation Running

After you initially install, you may simply run `docker compose up` without needing to use the script again. You may run `./install.sh` at any time again to reconfigure.

# Method 2: Manual Installation
If you don't want to use the script or are unable to use it, you can still manually execute the same steps that the script performs.

## Requirements
1. You must have [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/) installed.

## Installation
1. You must first create a copy of every file in the `config/` directory, removing the `.example` extension from each file.
2. Edit `config/cadence.env`
   1. Change all instances of `CADENCE_PASS_EXAMPLE` to a new password.
   2. Change all instances of `CADENCE_PATH_EXAMPLE` to an absolute path which contains music files (`.mp3`, `.flac`) for play. The target is not recursively searched.
   3. Change all instances of `CADENCE_RATE_EXAMPLE` to an integer that sets the song request cooldown period in seconds. Set this value to `0` to disable rate limiting.
3. Edit `config/icecast.xml`
   1. Change all instances of `CADENCE_PASS_EXAMPLE` to a new password.
   2. Change `CADENCE_HOST_EXAMPLE`, within `<hostname>`, to a URL you expect your audience to connect to. This value is what is set in the UI's stream source. This may be a DNS name or a public or private IP address. You can leave the default value `localhost` if your radio is meant to be accessible locally only.
4. Edit `config/liquidsoap.liq`
   1. Change all instances of `CADENCE_PASS_EXAMPLE` to a new password.
   2. If you changed `CADENCE_PATH_EXAMPLE` in step 2, change any instances of the default value `/music/` to match it here.
5. Edit `docker-compose.yml`
   1. If you changed `CADENCE_PATH_EXAMPLE` in step 2, change any instances of the `Volumes` defined, replacing `/music:/music` with `/YOURDIR:/YOURDIR`.
6. (_Optional_) Edit `config/nginx.conf`
   1. For advanced users deploying Cadence to a server with DNS, Cadence ships with a reverse proxy that can forward requests based on domain-name to backend services. Simply configure the `server_name` values with your domain names. The stream server domain should match the value you set in step 2.
7. `docker compose up`

# Method 3: Kubernetes
It is possible to deploy the entire Cadence Radio Stack to a Kubernetes cluster, without using Docker Compose at all. Manifests that do most of the heavy lifting are available in [cadence-k8s](https://github.com/kenellorando/cadence-k8s).