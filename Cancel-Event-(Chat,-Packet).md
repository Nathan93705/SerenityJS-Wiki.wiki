Some events are cancelable.

If you return `false` on the event, It will be canceled.
***
```ts
import { Packet } from '@serenityjs/bedrock-protocol';
import type { Serenity } from '@serenityjs/serenity';

//Only Needs To Be Ran Once
function cancelEvents(serenity: Serenity): void {
	serenity.network.on(Packet.Text, () => {
		return false //Returning False Cancels The Packet
	})
	serenity.network.on(Packet.CommandRequest, () => {
		return false //Returning False Cancels The Packet
	})
}
```