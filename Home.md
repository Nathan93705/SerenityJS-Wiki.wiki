# **Welcome to the SerenityJS Unoffical wiki!**

---

![](https://raw.githubusercontent.com/SerenityJS/serenity/legacy/public/serenityjs-banner.png)

## An example of what you can do with Serenity
Grab the network packet + Get IP Address & XUID
```ts
import { Packet } from '@serenityjs/bedrock-protocol';

serenity.network.on(Packet.Login, ({ session })=>{
	const ip = session.identifier.address //Grabs Ip
	let player = session.player //Grabs The Player Actor 
	const xuid = player.xuid //Grabs The Xuid From Actor
	const username = player.username //Grabs The Username From Actor
	console.log(`Connection: ${username}> IP=${ip}, XUID=${xuid}`); //Logs Info To Console
})
```

## Getting started - 

### Requirements:

[node.js](https://nodejs.org/)

[rust](https://www.rust-lang.org/tools/install)

IDE Software
- [Vscode](https://code.visualstudio.com/)
- [IntelliJ IDEA](https://www.jetbrains.com/idea/)
- [Xcode](https://developer.apple.com/xcode/)
- Etc..

### Recommended:

[GIT](https://git-scm.com/download)

***

### How to Install 

***

* Install with the terminal and GIT (Recommended)
```sh
git clone https://github.com/SerenityJS/serenity.git # clone the project
cd serenity # Enter to the serenity directory
yarn install # Installs Yarn
yarn build # Builds The Project
yarn dev # To Run The Server
```

***

* Install manually
```
1. Download the latest Version of Serenity
2. Make a folder then put the serenity zip in it
3. Extract the serenity zip inside the folder
4. Open A Terminal in the newly extracted folder
5. Run "yarn install" to install yarn
6. Run "yarn build" to build the project
7. Run "yarn dev" to start the server
```

***

### Discord
https://discord.gg/jUcC3q59zg

### Bug Report
https://github.com/SerenityJS/serenity/issues
