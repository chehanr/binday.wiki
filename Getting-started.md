## Content

1. [Running locally](#running-locally)
1. [Raspberry Pi](#raspberry-pi)
1. [Development](#development)
1. [Known issues](#known-issues)

## Running locally

### Required downloads

- [Docker Desktop](https://www.docker.com/products/docker-desktop)

### Localhost deployment

1. Install all the required tools.
1. Clone the project and `cd` into the project's root.
1. Create a `.env` file and provide the required environmental variables.
1. Connect the Arduino module. 
1. Run `docker-compose up --build`.

The server should now be available at [http://localhost:5000](http://localhost:5000)

## Raspberry Pi

### Requirements

- Raspbian or any other Linux distro installed.  
- Docker and docker-compose (Use [this](https://dev.to/rohansawant/installing-docker-and-docker-compose-on-the-raspberry-pi-in-5-simple-steps-3mgl) tutorial for reference.)

### Running

1. SSH into your Raspberry Pi.
1. Clone the project and `cd` into the project's root.
1. Create a `.env` file and provide the required environmental variables.
1. Connect the Arduino module. 
1. Run `docker-compose up --build`.

## Development

### Development tools

On top of the downloads mentioned [here](#required-downloads) there are a few more needed to setup a development environment.  

- [Python 3.8.2](https://www.python.org/downloads/release/python-382/)
- [Python Poetry](https://python-poetry.org/docs/#installation)
- [Visual Studio Code](https://code.visualstudio.com/download)
- Some VS Code extensions mentioned in the `.vscode/extensions.json` file.

### Setting up the dev environment

1. Install all the required tools.
1. Clone the project and `cd` into the project's root.
1. Create a `.env` file and provide the required environmental variables.
1. Install Python requirements by running `poetry install` in the project's root.
1. Fire up VS Code and when prompted, install the suggested extensions.
1. Run `docker-compose up --build`.

The server should now be available at [http://localhost:5000](http://localhost:5000)  

## Known issues

**`standard_init_linux.go:211: exec user process caused "no such file or directory"` error when building the docker containers.**

This error was observed on Windows machines and is the result of difference in EOL in the shell scripts in the `scripts/` folder.  

The easiest way to fix this is by opening the script files on VS Code and changing the End Of Line sequence from `CRLF` to `LF` by clicking the tab on the lower right corner.  

***

**`exec: "./scripts/entrypoint.sh": permission denied`**

This error is sometimes risen when running `docker-compose up`.  

To fix this issue run `chmod +x ./scripts/*.sh` on your terminal.  
