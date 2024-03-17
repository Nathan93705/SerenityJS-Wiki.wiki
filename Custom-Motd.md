Changing Motd
```ts
serenity.server.motd = "Funny New Thing" 
```
Dynamic Motd
```ts
import type { Serenity } from '@serenityjs/serenity';

//Only Needs To Be Ran Once
function startLoop(serenity: Serenity): void {
	let i = 0;
	const motd = ["Hello", "world", "bye"];

	const dynamicMotd = setInterval(() => {
		serenity.server.motd= motd[i];
		i++;
		if (i === motd.length) {
			i = 0;
		}
	}, 1000);
	serenity.on("Shutdown", () => {
		clearInterval(dynamicMotd);
	});
}
```