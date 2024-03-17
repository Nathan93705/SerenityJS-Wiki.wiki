At this moment their isnt a native way of registering command, but we can make a pseudo command buy changing some packets.

***

## registering command
```ts
import { Commands, Packet, PermissionLevel } from '@serenityjs/bedrock-protocol';

serenity.network.before(Packet.AvailableCommands, ({packet})=>{
	let command: Commands = {
		name: 'example', //Command Name
		description: 'example command', //Command Name
		flags: 0,
		permissionLevel: PermissionLevel.Member, //Command Permission Level "Operator", "Member", "Visitor", etc
		alias: 0,
		subcommands: [],
		overloads: []
	}
	packet.commands.push(command)
	return true
})
serenity.network.before(Packet.CommandRequest, ({packet, session})=>{
	if (packet.rawCommand.startsWith("/example")) {
		let player = session.player
		player.sendMessage("Example command ran")
		return false
	}
	return true
})
```

## Permission Levels
```ts
enum PermissionLevel {
    Visitor,
    Member,
    Operator,
    Custom
}
```