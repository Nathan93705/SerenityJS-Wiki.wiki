# **Welcome to the SerenityJS Unoffical wiki!**

---

![](https://raw.githubusercontent.com/SerenityJS/serenity/legacy/public/serenityjs-banner.png)

## An example of what you can do with Serenity
Making A Basic Plugin

```ts
import type { Logger, PlayerSpawned, Serenity } from '@serenityjs/serenity';
import { BasePlugin } from '@serenityjs/serenity';

/**
 * Sample plugin for the Serenity server.
 */
export default class SamplePlugin extends BasePlugin {
	// The constructor is not required, as it is inherited from the BasePlugin class.
	public constructor(serenity: Serenity, logger: Logger) {
		super(serenity, logger);

		// Listen to the PlayerSpawned event.
		this.serenity.before('PlayerSpawned', this.onPlayerSpawned.bind(this));
	}

	// Fires when the plugin is started.
	public startup(): void {
		this.logger.info('Sample plugin has started!');
	}

	// Fires when the plugin is stopped.
	public shutdown(): void {
		this.logger.info('Sample plugin has stopped!');
	}

	// Fires when a player sends a chat message.
	protected onPlayerSpawned(event: PlayerSpawned): boolean {
		// Send a welcome message to the player.
		event.player.sendMessage('Welcome to the server!');

		// Allow the event to continue.
		// If false, the event will be cancelled.
		return true;
	}
}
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
cd serenity # Enter to the bdsx directory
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
