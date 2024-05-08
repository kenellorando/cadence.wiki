The recommended way to install Cadence is to use the `./install.sh` script. All regular users are advised to install this way because it simplifies and semi-automates the configuration process.

It converts the `.example` configuration files and Docker Compose file into live ones, prompts you for necessary variables, and modifies everything accordingly.


# Requirements
You must have [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/install/) installed.

# Running the Script
Simply give execute permissions to the script and run:
```
chmod +x install.sh
./install.sh
```

The script will launch an interactive series of prompts that will ask you for configuration data. The Cadence stack will automatically launch after the last prompt is provided.

# Prompts

## [1/5] Absolute Path to Music

**Description**: The absolute path (the full file path starting with a `/`) of an accessible directory containing audio files such as `.mp3` or `.flac`. The target is not recursively searched, so only files at the base of the target will be added, not those in any subdirectory.

**Examples**: `/music/`, `/home/ken/Music/`

## [2/5] Stream Host Address

**Description**: The Cadence stack launches two publicly accessible servers: an Icecast server which broadcasts audio, and a web server which serves the frontend UI. The value you provide here will be set the name of the Icecast server, then injected back into the frontend to connect it back to Icecast. The value you provide here will depend on the audience you intend to broadcast to.

**Examples**:
- Using `localhost:8000` will set the frontend to always load a stream from `localhost:8000`. In other words, you cannot use a `localhost` value if you want to have a radio available beyond the machine it is running on.
- Using a home NAT IP like `192.168.0.11:8000` will set the frontend to always load a stream from `192.168.0.11:8000`. The radio can be accessible from other devices on the same local network.
- Using a public DNS name like `myradio.mydomain.com` will set the frontend to load from that URL. On my demo site, I use the subdomain `stream.cadenceradio.com` here.

The Cadence frontend will infer the stream URL protocol (`http`, `https`) based on how the site is accessed, so if you connect to the UI over `http`, it will attempt to load the stream over `http`.

## [3/5] Rate Limiter Timeout

**Description**: Cadence has a simple built-in rate limiter which can prevent single IP addresses from making more than one song request in some time-frame. This is provided to help prevent anyone from requesting something a hundred times, clogging the request queue. The value you provide here is an integer which represents the time in seconds a listener must wait after making a request before they can make another one. You can set this to `0` to disable.

**Examples**: `180` (3 minutes), `0` (disable rate limiting)

## [4/5] Service Password

**Description**: This is a password which will allow your Cadence stream and source services to talk to each other. This can be any non-zero length value. Your input is hidden as you type.

**Examples**: (anything, as long as the value is not blank)

### [5/5] Enable Reverse Proxy

**Description**: Cadence ships with an nginx container which automatically sets up a reverse proxy to route external traffic hitting your server to the correct Cadence services. You will first be prompted to disable or enable this feature. If you are not bringing your own domain names (e.g. you are hosting locally or on your local network only) then you should disable this. If you are running a server with your own reverse proxy, you may also want to disable this.

**Examples**: A reverse proxy will be configured if you respond `y` or `Y`. A prompt will ask you to provide a stream domain and a web UI domain that will be set up in the reverse proxy. When I use this option, I provide `stream.cadenceradio.com` for my stream domain and `cadenceradio.com` for my web UI domain. Note the stream domain should be the same as the value you set in `[2/5] Stream Host Address`.

If you answer anything other than `y` or `Y`, setup will skip reverse proxy installation.

## Post Installation Running

Run `./install.sh` at any time again to reconfigure your stack.

After initial installation, you may simply run `docker compose up` (or `docker compose --profile nginx up` to start with the reverse proxy) without needing to use the script again. 