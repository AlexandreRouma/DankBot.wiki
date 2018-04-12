## Disclaimer
This page isn't done yet :/

## Install NodeJS
DankBot requires NodeJS to run.
### On Windows / OSX
You can download version 8.x.x on the [official nodejs website](https://nodejs.org/en/download/)

### On Linux
To install NodeJS on Linux, run the following commands in order
```BASH
sudo apt-get update
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
```

## Downloading DankBot
On the [Releases page](https://github.com/AlexandreRouma/DankBot/releases) Download the latest release by clicking
"Source code (zip)"

Now, extract it in the folder you wish.

## Installing dependencies
### NodeJS dependencies
Open the terminal of your choice (CMD, PowerShell, Bash, etc...) and run

`npm install`

### FFMPEG
The bot requires FFMPEG to play music.

### On Windows
Download the latest FFMPEG release [here](https://ffmpeg.zeranoe.com/builds/), install it, and make sure you add it to the path.

### On Linux
Open the terminal of your choice and run

`sudo apt-get install ffmpeg`

### Verifying it's correctly installed
To make sure you installed ffmpeg correctly, open the terminal of your choice and run

`ffmpeg --version`

## Running DankBot
To run DankBot, open the terminal of your choice and run

`node index.js`

in the directory where you installed DankBot.