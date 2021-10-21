# Installation

## Prerequisites
- Node.js 16.7.0 ([Download](https://nodejs.org/download/release/v16.7.0/node-v16.7.0-x64.msi))
- npm > 7.21.1 (should be included in node.js)
- MongoDB (newest) ([Download](https://www.mongodb.com/try/download/community))
- at least 3GB of additional free disk space
- Riot API Key (for runes and postgame features)
- Client with Observer Tool installed ([Github](https://github.com/RCVolus/league-observer-tool))

***

- Download the full source from github
- Extract the folder to the directory you want to run the tool from
- Open PowerShell in the extracted folder (shift-right click -> open powershell here)
- > `npm install` (if the install fails, you might be able to fix this by deleting package-lock.json in the extracted folder)
- > `npm run build:modules` (if an error like "package busy or locked" is thrown, run the command a 2nd time)
These commands may take a while depending on your setup, leave this window open.

Navigate to [...]\league-prod-toolkit-develop\modules\config and edit config.dist.json:
- replace "RGAPI-SECRETKEY" with your Riot API Key
- replace DB username and password if your installation requires this (defaults to username "root" and no password)

Go back to PowerShell and run `npm start` to start the server
The dashboard is now available at http://localhost:3003/
