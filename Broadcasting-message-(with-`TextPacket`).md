# Example
```ts
function Broadcast(message: string): void {
	const pkt = new Text();
	pkt.type = ChatTypes.Raw;
	pkt.message = message;
	for (const [, session] of serenity.network.sessions) {
		session.send(pkt);
	}
}
```