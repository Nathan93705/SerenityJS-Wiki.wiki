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
